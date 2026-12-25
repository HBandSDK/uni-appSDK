<template>
	<!--pages/function_test/dial_operate/dial_add_background/index.wxml-->
	<view class="page">
		<view style="height: 100rpx;"></view>
		<view class="blue-btn" @click="fetchDialInfo">1.获取表盘信息</view>
		<view style="padding: 20rpx; font-size: 26rpx;">
			<view>边框：{{border}}</view>
			<view>屏幕：{{resolution}}</view>
			<view>缩略图：{{thumbnails}}</view>
			<view>屏幕类型：{{screenType}}</view>
		</view>
		<view style="height: 60rpx;"></view>
		<view class="blue-btn" @click="clickWay1">2.裁剪图片</view>
		<view style="height: 100rpx;"></view>
		<!-- <view  class="blue-btn" catchtap="clickWay2">方式二:传输资源文件</view> -->
		<view style="height: 100rpx;"></view>
		<view class="blue-btn" @click="clickCancelTransfer">取消传输</view>
		<view>{{transferProgressText}}</view>

		<view>{{fileName}}</view>
		<image :src="pathImage" mode="" />
	</view>

</template>

<script lang="ts">
	import {
		RCSPOpSystemInfo,
		RCSPOpWatch,
		RCSPOpWatchDial
	} from "../../../jieli_sdk/lib/rcsp-impl/rcsp";
	import {
		OPDirectoryBrowse,
		OPLargerFileTrans
	} from "../../../jieli_sdk/jl_lib/jl-rcsp-op/jl_op_watch_1.1.0";
	import {
		veepooBle,
		veepooFeature
	} from '../../../common/index.js';
	import { BleDataHandler } from "../../../jieli_sdk/lib/ble-data-handler";
	export default {
		data() {
			return {
				isTransfering: false,
				transferProgressText: "",
				imgs: "../../../image/dial_icon3_main.png",
				fileName: "",
				devScreenWidth: 240,
				devScreenHeight: 280,
				pathImage: '',
				customType: '',
				screenType: '',
				border: [],
				resolution: [],
				thumbnails: []
			}
		},
		onLoad(options) {
			this.pathImage = options.pathImage

			console.log("options.pathImage=>", options)

			// 订阅 TYPE 46，拿设备上报的 customDialType
			this.subscribeDialNotify()

			// 获取屏幕信息
			RCSPOpWatch?.getFlashInfo().then((res) => {
				if (res && res.width && res.height) {
					this.devScreenWidth = res.width
					this.devScreenHeight = res.height
				}
				console.log("devScreenWidth : " + this.devScreenWidth);
				console.log("devScreenHeight : " + this.devScreenHeight);
			}).catch((error) => {
				console.error("getFlashInfo 失败", error)
			})
		},
		onShow() {
			BleDataHandler.init()
		},

		onUnload() {
			RCSPOpWatchDial?.cancelAddWatchResourseFile()
		},
		methods: {
			/**
			  * 生命周期函数--监听页面加载
			  */
			// onLoad(options) {

			// 	this.pathImage = options.pathImage

			// 	console.log("options.pathImage=>", options)

			// 	// 获取屏幕信息
			// 	RCSPOpWatch?.getFlashInfo().then((res) => {
			// 		this.devScreenWidth = res.width
			// 		this.devScreenHeight = res.height
			// 		console.log("addBg-devScreenWidth : " + res.width);
			// 		console.log("addBg-devScreenHeight : " + res.height);
			// 	})
			// },
			saveFile(fs : WechatMiniprogram.FileSystemManager, filePath : string, data : Uint8Array) {
				fs.writeFileSync(filePath, data.buffer)
				console.log("writeFileSync : ", data);
				console.log("filePath : ", filePath);

				uni.saveImageToPhotosAlbum({
					filePath: filePath,
					success() {
						uni.showToast({
							title: '保存成功'
						})
					},
					fail() {
						uni.showToast({
							title: '保存失败',
							icon: 'none'
						})
					}
				})
			},
			onShow() {

			},
			uint8ArrayToHex(uInt8Array : any) {
				return uInt8Array.map((byte : any) => byte.toString(16).padStart(2, '0')).join('');
			},
			// 订阅 TYPE 46，拿到设备上报的 customDialType
			subscribeDialNotify() {
				const self = this
				try {
					veepooBle.veepooUniAppSDKNotifyMonitorValueChange(function (e : any) {
						if (e && e.type == 46 && e.content) {
							self.customType = e.content.customDialType
							console.log("[表盘信息] 收到 customDialType=", self.customType)
						}
					})
				} catch (error) {
					console.warn("[表盘信息] 订阅 notify 失败", error)
				}
			},

			// 手动触发：先读取自定义背景，再获取屏幕信息（与 uiStyle 一致）
			fetchDialInfo() {
				const self = this
				uni.showLoading({ title: "获取中" })
				try {
					veepooFeature.veepooSendReadCustomBackgroundDailManager({ type: 2 })
					console.log("[表盘信息] 已发送读取自定义背景")
				} catch (error) {
					console.warn("[表盘信息] 读取自定义背景失败", error)
				}
				setTimeout(() => {
					const type = self.customType
					console.log("[表盘信息] customType=", type, " 获取屏幕信息 type=", type)
					try {
						veepooFeature.veepooSendGetCustomDialInfoManager({ type }, function (e : any) {
							uni.hideLoading()
							console.log("[表盘信息] 屏幕信息=》", e)
							if (!e) return
							self.border = e.border || []
							self.resolution = e.resolution || []
							self.thumbnails = e.thumbnails || []
							// square/长方形 或 circle 圆形
							self.screenType = e.screenType || ''
							if (self.resolution.length >= 2) {
								self.devScreenWidth = self.resolution[0]
								self.devScreenHeight = self.resolution[1]
							}
							uni.showToast({ title: "获取成功", icon: "none" })
						})
					} catch (error : any) {
						uni.hideLoading()
						console.error("[表盘信息] 获取屏幕信息失败", error && error.stack ? error.stack : error)
						uni.showToast({ title: "获取失败", icon: "none" })
					}
				}, 800)
			},

			//裁剪图片
			clickWay1() {
				let self = this;
				uni.chooseMedia({
					count: 1,
					mediaType: ['image'],
					sizeType: ['original'],
					success: (res) => {
						console.log("选择图片", res);
						const imagePath = res.tempFiles[0].tempFilePath
						let url = '/pages/dial/addBg/dial_bg_image/dial_bg_image?imagePath=' + encodeURIComponent(imagePath) +
							"&width=" + this.devScreenWidth + "&height=" + this.devScreenHeight
						// 把手动获取到的边框/缩略图尺寸一并传入裁剪页
						if (this.border.length >= 2) {
							url += "&borderW=" + this.border[0] + "&borderH=" + this.border[1]
						}
						if (this.thumbnails.length >= 2) {
							url += "&thumbW=" + this.thumbnails[0] + "&thumbH=" + this.thumbnails[1]
						}
						if (this.screenType) {
							url += "&screenType=" + encodeURIComponent(this.screenType)
						}
						console.log("[表盘信息] 跳转裁剪页 url=", url)
						uni.navigateTo({
							url,
							events: {
								// 返回的数据
								onDialBgData: (resDialBg : { data : any }) => {
									console.log("resDialBg==+>", resDialBg);
									// 发送数据 分词发送，先发送缩略图，在发送背景图，固定名字
									this._handleDialBgData(resDialBg.data);

								}
							}
						})
					}
				})
				return
			},
			clickCancelTransfer() {
				RCSPOpWatchDial?.cancelAddWatchResourseFile()
			},

			// 发送缩略图
			_handleDialBgData(data : any) {
				let self = this;
				console.log("onDialBgData :  ", data);
				setTimeout(() => {
					const lastModifyTime = (new Date()).getTime()
					console.log(" lastModifyTime " + lastModifyTime);
					// 固定文件名，无需手动输入
					const fileName = 'bgp_w000'

					const transferCallback : OPLargerFileTrans.TransferTaskCallback = {
						onError: (code : number) => {
							console.error("[缩略图] 传输失败 code=", code)
							self.transferProgressText = "传输失败，code:" + code
							self.isTransfering = false
						},
						onStart: () => {
							console.log("[缩略图] 开始传输")
							self.transferProgressText = "开始传输"
							self.isTransfering = true
						},
						onProgress: (progress : number) => {
							console.log("[缩略图] 进度=", progress)
							self.transferProgressText = "正在传输，进度:" + progress
						},
						onSuccess: () => {
							console.log("[缩略图] 传输完成")
							self.transferProgressText = "传输成功"
							self.isTransfering = false
						},
						onCancel: (_code : number) => {
							console.warn("[缩略图] 传输取消")
							self.transferProgressText = "传输取消"
							self.isTransfering = false
						}
					}

					if (!RCSPOpWatchDial) {
						console.error("RCSPOpWatchDial 为 undefined，请检查蓝牙是否连接")
						uni.showToast({ title: "蓝牙未连接", icon: "error" })
						return
					}

					// 缩略图使用 data1（已修复生成链路）；生成失败时数据为空，会在此提示
					const thumbSource = data.data1
					console.log("[缩略图] 数据来源=data1，长度=", thumbSource ? thumbSource.byteLength : 0)
					if (!thumbSource || !thumbSource.byteLength) {
						console.error("data.data1 为空，缩略图生成失败")
						uni.showToast({ title: "缩略图生成失败", icon: "none" })
						return
					}

					const fileDataBuffer = thumbSource instanceof ArrayBuffer ? thumbSource : (thumbSource.buffer ? thumbSource.buffer : thumbSource)
					console.log("[缩略图] 文件名=", fileName, " 传输长度=", fileDataBuffer.byteLength,
						" 绘制尺寸=", data.smallDevScreenWidth, "x", data.smallDevScreenHeight,
						" 设备分辨率=", this.devScreenWidth, "x", this.devScreenHeight)

					RCSPOpWatchDial.addWatchResourseFile(fileDataBuffer, fileName, lastModifyTime, true, transferCallback).then((res) => {
						self.fileName = fileName
						// 不用 instanceof：App 端可能存在模块多实例，导致 File 判断失败
						console.log("[缩略图] 返回对象=", res, " getName=", typeof (res as any)?.getName)
						if (res && typeof (res as any).getName === 'function') {
							console.log("[缩略图] 调用 setDialCustomBackground")
							RCSPOpWatchDial?.setDialCustomBackground(res).then((r) => {
								console.log("[缩略图] setDialCustomBackground 成功=", r, "，开始上传背景图")
								self._handleDialBgData2(data)
							}).catch((error) => {
								console.error("[缩略图] setDialCustomBackground 失败=>", error)
								self.transferProgressText = "缩略图设置失败"
							})
						} else {
							console.warn("[缩略图] addWatchResourseFile 返回非 File 对象=>", res)
							self.transferProgressText = "设备未返回文件对象，请刷新表盘后重试"
						}
					}).catch((error) => {
						console.error("[缩略图] addWatchResourseFile 失败=>", error)
						self.transferProgressText = "缩略图传输失败"
					})
				}, 1500);
			},

			// 发送背景图片
			_handleDialBgData2(data : any) {
				let self = this;
				console.log("onDialBgData :  ", data);
				const lastModifyTime = (new Date()).getTime()
				console.log(" lastModifyTime " + lastModifyTime);

				if (data) {
					const lastModifyTime = (new Date()).getTime()
					console.log(" lastModifyTime " + lastModifyTime);

					const fileName = 'bgp_w001'
					if (!fileName.toUpperCase().startsWith("BGP_")) {
						uni.showToast({ title: "文件名应为bgp_xxxx或者BGP_xxxx", icon: "error" })
						return
					}
					const transferCallback : OPLargerFileTrans.TransferTaskCallback = {
						onError: (code : number) => {
							self.transferProgressText = "传输失败，code:" + code
							self.isTransfering = false
						},
						onStart: () => {
							self.transferProgressText = "开始传输"
							self.isTransfering = true
						},
						onProgress: (progress : number) => {
							self.transferProgressText = "正在传输，进度:" + progress
						},
						onSuccess: () => {
							self.transferProgressText = "传输成功"
							self.isTransfering = false


							// 切换自定义背景表盘
							setTimeout(() => {

								let value = {
									control: 1,// 设置 1 读取
									style: 0, // 风格
									styleType: 2 // 0 默认表盘 1 表盘市场  2 自定义表盘
								}
								console.log("value=>", value)
								veepooFeature.veepooSendSwitchCustomBGUIDialManager(value)
							}, 500);

							// 切换自定义UI风格，切换
							setTimeout(() => {
								let value = {
									timePosition: 7,
									timeTopPosition: 2,
									timeButtomPosition: 3,
									isDefaultBg: 0,
									timeColor: [251, 251, 251]
								}
								console.log("value=>", value);
								veepooFeature.veepooSendSetupCustomBackgroundDialDataManager(value)
							}, 1000);


						},
						onCancel: (_code : number) => {
							self.transferProgressText = "传输取消"
							self.isTransfering = false
						}
					}


					console.log("fileName===>", fileName)
					console.log("data.data2=>", data.data2)
					if (!RCSPOpWatchDial) {
						console.error("RCSPOpWatchDial 为 undefined，请检查蓝牙是否连接")
						uni.showToast({ title: "蓝牙未连接", icon: "error" })
						return
					}
					if (!data.data2) {
						console.error("data.data2 为空，bmpConvert 可能返回 undefined，请检查图片像素尺寸是否匹配宽*高*4")
						uni.showToast({ title: "图片数据转换失败", icon: "error" })
						return
					}
					const fileDataBuffer2 = data.data2 instanceof ArrayBuffer ? data.data2 : (data.data2.buffer ? data.data2.buffer : data.data2)
					RCSPOpWatchDial.addWatchResourseFile(fileDataBuffer2, fileName, lastModifyTime, true, transferCallback).then((res) => {
						self.fileName = fileName
						if (res instanceof OPDirectoryBrowse.File) {
							console.log("res====>", res)
							console.log("res====>", res.getName())
							RCSPOpWatchDial?.setDialCustomBackground(res).then((res) => {
								console.log("发送数据")
								console.log("res=>", res)
								//设置成功
							}).catch((error) => {
								console.error("setDialCustomBackground 失败=>", error)
							})

						} else {
							console.warn("addWatchResourseFile 返回非 File 对象=>", res)
						}
					}).catch((error) => {
						console.error("addWatchResourseFile 失败=>", error)
					})
				}

			},
		}
	}
</script>

<style>
	.page {
		width: 100%;
		height: 100%;
		background-color: #F8FAFCFF;
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.blue-btn {
		width: 686rpx;
		height: 96rpx;
		background: #398BFF;
		border-radius: 48rpx;
		align-content: center;

		font-size: 30rpx;
		font-family: PingFangSC-Medium, PingFang SC;
		font-weight: 500;
		color: #FFFFFF;
		line-height: 96rpx;
		text-align: center;
	}
</style>