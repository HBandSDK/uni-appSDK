<template>
	<view class="network-dial">
		<view class="get-custom-dial" @click="setJLVerify"><button
				style="margin: 30rpx  auto;background-color: white;">杰理认证</button></view>
		<view class="get-custom-dial" style="display: flex;">

			<!-- <view style="height: 30px; padding: 0 10px;background-color: #ffffff;" @click="removeGetIndex">Index - 1</view> -->
			<button style="margin: 30rpx  auto;background-color: white;" @click="getData">获取数据</button>
			<!-- <view style="height: 30px; padding: 0 10px;background-color: #ffffff;" @click="addGetIndex">Index + 1</view> -->


		</view>
		<text>注意：传输完成后需刷新表盘列表，才能正常上传表盘</text>
		<view class="get-custom-dial" @click="clickStartTransferDialFile"><button
				style="margin: 30rpx  auto;background-color: white;">开始传输</button></view>

		<text>{{transferProgressText}}</text>





		<view class="dial-box">
			<view class="box-item" v-for="(item,index) in resultList" :key="index">
				<view class="Image" @click="downloadDial(item.name)">
					<image style="width: 100%; height: 100%;" :src="item.previewUrl" mode="" />
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	// pages/networkDial/index.ts
	import {
		veepooBle,
		veepooFeature
	} from '../../common/index.js';
	import {
		veepooJLGetFileDataManager,
		veepooJLAddDialTransferStartManager,
		veepooJLAuthenticationManager,
		veepooJLGetDialListManager,
		veepooJLDeleteDialManager
	} from '../../jieli_sdk/index';
	import {
		BleDataHandler
	} from '../../jieli_sdk/lib/ble-data-handler';
	import {
		RCSPManager,
		RCSP
	} from "../../jieli_sdk/lib/rcsp-impl/rcsp";
	import {
		DeviceManager,
		DeviceBluetooth
	} from "../../jieli_sdk/lib/rcsp-impl/dev-bluetooth";
	import {
		BluetoothDevice
	} from "../../jieli_sdk/lib/rcsp-protocol/rcsp-util";


	export default {
		data() {
			return {
				device: {},
				dialInfo: {},
				resultList: [], // 表盘列表
				fileData: {},
				transferProgressText: '',
				dialList: {}, // 设备表盘列表
				getIndex: 1, // 请求的页数
				connectedDeviceId: '',
				// 杰里协议回调持有（原 WeChat 工程的 _RCSPWrapperEventCallback）
				_RCSPWrapperEventCallback: null,
				customBackgroundList: [],
				fetching: false, // 防止重复点击「获取数据」导致请求乱序、结果被空数据覆盖
				fetchSeq: 0
			}
		},

		onLoad() {
			let device = uni.getStorageSync('bleInfo');
			this.device = device;

			// 注意，需先订阅vp指令，在订阅杰里
			this.notifyMonitorValueChange();

			setTimeout(() => {
				BleDataHandler.init(); // 接受杰理数据
			}, 100);

			this._RCSPWrapperEventCallback = new RCSP.RCSPWrapperEventCallback()
			this._RCSPWrapperEventCallback.onEvent = (event) => {
				if (event.type === "onSwitchUseDevice") {
					const connectedDeviceId = event.onSwitchUseDeviceEvent && event.onSwitchUseDeviceEvent.device ?
						event.onSwitchUseDeviceEvent.device.deviceId : undefined
					console.log(" onSwitchUseDevice111: " + connectedDeviceId);
					this.connectedDeviceId = connectedDeviceId == undefined ? "" : connectedDeviceId

					if (connectedDeviceId != undefined) {
						setTimeout(() => {
							console.log(
								'==================================认证成功====================================='
							);

						}, 300);
					}
				}
			}
			RCSPManager.observe(this._RCSPWrapperEventCallback)
		},

		onShow() {
			this.getCustomDial();
		},

		onUnload() {
			if (this._dialInfoTimer) {
				clearInterval(this._dialInfoTimer)
				this._dialInfoTimer = null
			}
		},

		methods: {
			// 获取自定义背景表盘信息
			getCustomDial() {
				// 1 表盘市场ui信息  2 自定义表盘信息 3 全套ui信息
				let data = {
					type: 1
				}
				veepooFeature.veepooSendReadCustomBackgroundDailManager(data);
			},

			// 添加获取页数
			addGetIndex() {
				this.getIndex = this.getIndex + 1
				this.getData();
			},

			// 减少获取页数
			removeGetIndex() {
				if (this.getIndex != 1) {
					this.getIndex = this.getIndex - 1
				}
				this.getData();
			},

			// 接口
			getData() {
				let self = this;
				if (self.fetching) {
					return
				}
				// 表盘市场数据依赖设备上报的 TYPE 46（dialInfo）。若刚进页面或通知未到就点击，
				// dialInfo 为空会导致请求返回空列表，表现为「点击获取数据没显示」，这里先补读一次再请求
				if (!self._hasDialInfo()) {
					self.getCustomDial()
					let waited = 0
					if (self._dialInfoTimer) {
						clearInterval(self._dialInfoTimer)
					}
					self._dialInfoTimer = setInterval(() => {
						waited += 200
						if (self._hasDialInfo()) {
							clearInterval(self._dialInfoTimer)
							self._dialInfoTimer = null
							self._requestNetworkDial()
						} else if (waited >= 2000) {
							clearInterval(self._dialInfoTimer)
							self._dialInfoTimer = null
							// 没等到 TYPE 46 也继续请求：小程序端可能是通知未就绪，
							// 直接拦截会让页面完全不可用，交给请求结果给出明确提示
							console.log("[网络表盘] 未收到 TYPE 46，使用当前 dialInfo 继续请求")
							self._requestNetworkDial()
						}
					}, 200)
					return
				}
				self._requestNetworkDial()
			},

			_hasDialInfo() {
				const info = this.dialInfo
				return !!(info && Object.keys(info).length > 0)
			},

			_requestNetworkDial() {
				let self = this;
				let dialInfo = self.dialInfo;
				console.log('这个时获取的dailInfo==>', dialInfo)
				let data = {
					version: "02.21.04.07-5983",
					// version: "11.95.01.00-6702",
					// version: "01.05.02.00-5376",
					// version: "01.05.02.00-5840",
					// dialInfo: { "dataAddress": 0, "writeDataLength": 614733, "binProtocol": 2, "dataUseType": 1, "dialShape": 56, "ImageId": 0 },
					// dialInfo: { "dataAddress": dialInfo.dataAddress, "writeDataLength": dialInfo.writeDataLength, "binProtocol": dialInfo.binProtocol, "dataUseType": dialInfo.dataUseType, "dialShape": dialInfo.dialShape, "ImageId": dialInfo.ImageId },
					// dialInfo: { "dataAddress": 0, "writeDataLength": 532597, "binProtocol": 2, "dataUseType": 1, "dialShape": 48, "ImageId": 0 },
					// version: "01.05.02.00-5840",
					// dialInfo: { "dataAddress": dialInfo.dataAddress, "writeDataLength": dialInfo.writeDataLength, "binProtocol": dialInfo.binProtocol, "dataUseType": dialInfo.dataUseType, "dialShape": dialInfo.dialShape, "ImageId": dialInfo.ImageId },
					// dialInfo: {
					// 	"dataAddress": 0,
					// 	"writeDataLength": 614733,
					// 	"binProtocol": 2,
					// 	"dataUseType": 1,
					// 	"dialShape": 53,
					// 	"ImageId": 0
					// },
					// dialInfo: {
					// 	// "dataAddress": 0,
					// 	// "writeDataLength": 5907609,
					// 	// "binProtocol": 2,
					// 	// "dataUseType": 1,
					// 	// "dialShape": 61,
					// 	// "ImageId": 0
					// 	"dataAddress": 0,
					// 	"writeDataLength": 1019837,
					// 	"binProtocol": 2,
					// 	"dataUseType": 1,
					// 	"dialShape": 67,
					// 	"ImageId": 0
					// },
					dialInfo: this.dialInfo,
					pageIndex: this.getIndex, // 当前页数
					pageSize: 24, // 数据条数
				}

				let resut = veepooFeature.veepooGetNetworDialManager(data);
				if (!resut || typeof resut.then !== 'function') {
					uni.showToast({
						title: "获取表盘数据失败，请检查网络后重试",
						icon: "none"
					})
					return
				}
				self.fetching = true
				const seq = ++self.fetchSeq
				uni.showLoading({
					title: "获取中"
				})
				resut.then((result) => {
					// 只处理最后一次请求，避免连续点击时旧请求把新结果覆盖成空列表
					if (seq !== self.fetchSeq) return
					self.fetching = false
					uni.hideLoading()
					console.log("resut==>", result && result.data)
					const list = (result && result.data && result.data.results) || []
					self.resultList = list
					if (list.length === 0) {
						uni.showToast({
							title: "没有获取到表盘数据，请确认设备型号/固件版本匹配",
							icon: "none"
						})
					}

					// 获取杰理表盘列表
					veepooJLGetDialListManager(function(res) {
						console.log("result=>", res)
						if (!res) return
						self.dialList = res.dialList
						self.customBackgroundList = res.customBackgroundList
						console.log("手环表盘列表dialList=>", self.dialList)
					})
				}, (err) => {
					if (seq !== self.fetchSeq) return
					self.fetching = false
					uni.hideLoading()
					console.log("err=>", err);
					uni.showToast({
						title: "获取表盘数据失败，请稍后重试",
						icon: "none"
					})
				})


			},


			// 杰理认证
			setJLVerify() {
				let self = this;
				// 认证前确保 AE02 通知监听处于已注册状态（init 幂等，小程序端会重新注册）
				BleDataHandler.init()
				let info = uni.getStorageSync('bleInfo')
				// 杰里设备认证
				let device = info;

				DeviceManager.connecDevice(device);
			},

			// 开始传输
			// clickStartTransferDialFile() {
			// 	let self = this;
			// 	// 传输前再次确保收包监听已注册，避免断连/重连后 SDK 清空监听导致 RCSP 收不到回包
			// 	BleDataHandler.init()
			// 	let fileData = this.fileData;
			// 	// fileData 初始为 {}，没有 length；必须校验 dialData 是否已读取成功
			// 	if (!fileData || !fileData.dialData || fileData.dialData.length <= 0) {
			// 		uni.showToast({
			// 			title: "请先下载表盘",
			// 			icon: "none"
			// 		})
			// 		return
			// 	}
			// 	console.log("点击了开始传输");

			// 	console.log("查看设备列表中是否存在已下载的设备")
			// 	let deteleState = false;
			// 	let deteleFile = {}
			// 	// 获取表盘列表
			// 	let dialList = self.dialList;
			// 	let resultList = self.resultList;

			// 	console.log("dialList==>", dialList);
			// 	console.log("resultList==>", resultList)
			// 	for (let i = 0; i < dialList.length; i++) {
			// 		let Item = dialList[i];
			// 		let fileName = (Item.name).toLowerCase();
			// 		for (let j = 0; j < resultList.length; j++) {
			// 			let JTem = resultList[j];
			// 			let name = JTem.fileUrl.split("/");
			// 			//  如此存在，那么先删除
			// 			if (fileName == name[name.length - 1]) {
			// 				console.log("fileName===>", fileName);
			// 				console.log("name===>", name)
			// 				deteleFile = Item
			// 				deteleState = true
			// 			}
			// 		}
			// 	}

			// 	console.log("deteleState===>", deteleState)
			// 	console.log("deteleFile===>", deteleFile)

			// 	// 如果为真，删除，否则直接传输
			// 	if (deteleState) {
			// 		veepooJLDeleteDialManager(deteleFile, function(result) {
			// 			console.log("result删除表盘=>", result)
			// 			// 删除完成，传输数据
			// 			veepooJLAddDialTransferStartManager(fileData, function(result) {
			// 				self._handleTransferResult(result)
			// 				deteleState = false
			// 				deteleFile = {}
			// 			})
			// 		})
			// 	} else {
			// 		veepooJLAddDialTransferStartManager(fileData, function(result) {
			// 			self._handleTransferResult(result)
			// 		})
			// 	}

			// },

			// 开始传输
			clickStartTransferDialFile() {
				let self = this;
				BleDataHandler.init();
				let fileData = this.fileData;

				if (!fileData || !fileData.dialData || fileData.dialData.length <= 0) {
					uni.showToast({
						title: "请先下载表盘",
						icon: "none"
					})
					return
				}

				console.log("点击了开始传输")

				uni.showLoading({
					title: "准备中"
				})
				veepooJLGetDialListManager(function(res) {
					uni.hideLoading()
					if (!res || res.error) {
						uni.showToast({
							title: (res && res.error) || "获取表盘列表失败，请重新认证后重试",
							icon: "none"
						})
						return
					}
					self.dialList = res.dialList || []
					self.customBackgroundList = res.customBackgroundList || []
					self._startTransferWithFreshList(fileData)
				})
			},

			_startTransferWithFreshList(fileData) {
				let self = this;
				let fileName = (fileData.fileName || '').toLowerCase()

				let marketNames = {}
				let marketList = self.resultList || []
				for (let i = 0; i < marketList.length; i++) {
					const url = marketList[i] && marketList[i].fileUrl
					if (!url) continue
					const segments = String(url).split('/')
					const name = (segments[segments.length - 1] || '').toLowerCase()
					if (name) marketNames[name] = true
				}
				let dialList = self.dialList || []
				let deleteFile = null

				// 先找同名文件（上传终端残留、重复上传同一表盘）
				for (let i = 0; i < dialList.length; i++) {
					if ((dialList[i].name || '').toLowerCase() === fileName) {
						deleteFile = dialList[i]
						break
					}
				}

				// 没有同名时，删除一个市场表盘以腾出槽位（单槽设备的关键步骤）
				if (!deleteFile) {
					for (let i = 0; i < dialList.length; i++) {
						if (marketNames[(dialList[i].name || '').toLowerCase()]) {
							deleteFile = dialList[i]
							break
						}
					}
				}

				console.log("待删除的旧表盘=>", deleteFile)

				const doTransfer = () => {
					veepooJLAddDialTransferStartManager(fileData, function(result) {
						self._handleTransferResult(result)
					})
				}

				if (!deleteFile) {
					doTransfer()
					retur
				}

				// 删除失败必须中止上传，避免设备创建文件失败显示 code:1
				veepooJLDeleteDialManager(deleteFile, function(result) {
					console.log("删除旧表盘结果=>", result)
					if (!result || result.deteleState !== true) {
						uni.showToast({
							title: "删除旧表盘失败，请刷新表盘列表后重试",
							icon: "none"
						})
						return
					}
					doTransfer()
				})
			},


			// 传输回调统一处理：错误要显示出来，不能只停在控制台
			_handleTransferResult(result) {
				console.log("传输进度result=>", result);
				if (!result) {
					return
				}
				if (result.error) {
					this.transferProgressText = result.error
					uni.showToast({
						title: result.error,
						icon: "none"
					})
					return
				}
				this.transferProgressText = result.transferProgressText
			},

			downloadDial(name) {
				let self = this;
				console.log("name=>", name);
				let resultList = self.resultList;
				let currentItem = {}
				resultList.forEach((item, index) => {
					if (item.name == name) {
						console.log("item==>", item);
						currentItem = item;
					}
				})


				uni.downloadFile({
					url: currentItem.fileUrl,
					success: function(res) {
						if (res.statusCode === 200) {
							var tempFilePath = res.tempFilePath;
							console.log("res==>", res)
							console.log('文件下载成功，临时路径为：', tempFilePath);
							let Time = Date.now(); // 记录下载开始时间
							let names = currentItem.fileUrl.split("/");
							console.log("name==>", names[names.length - 1])
							console.log("Time=>", Time)
							let tempFilePaths = {
								path: tempFilePath,
								size: res.dataLength,
								name: names[names.length - 1],
								time: Time
							}
							veepooJLGetFileDataManager(tempFilePaths, function(fileResult) {
								console.log("获取文件成功==>", fileResult);
								if (fileResult && fileResult.error) {
									uni.showToast({
										title: fileResult.error,
										icon: "none"
									})
									return
								}
								self.fileData = fileResult
							})

							return
							// 保存到磁盘
							let dialStorageList = uni.getStorageSync("dialStorageList");
							if (!dialStorageList) {
								let obj = {
									name: currentItem.name,
									path: tempFilePath
								}
								let arr = [obj]
								uni.setStorageSync("dialStorageList", arr)
							} else {
								let obj = {
									name: currentItem.name,
									path: tempFilePath
								}
								dialStorageList.push(obj);
								uni.setStorageSync("dialStorageList", dialStorageList)
							}

							// 在成功回调中可以继续其他操作，比如保存文件或者展示文件等
						} else {
							console.log('文件下载失败，HTTP 状态码：', res.statusCode);
						}
					},
					fail: function(err) {
						console.log('文件下载失败：', err);
					}
				})
			},


			notifyMonitorValueChange() {
				let self = this;
				veepooBle.veepooUniAppSDKNotifyMonitorValueChange(function(e) {
					console.log("e=>", e);
					console.log("表盘信息===e==>", e)
					if (e.type == 46) {
						self.dialInfo = e.content
					}
				})
			},
		}
	}
</script>

<style>
	page {
		background-color: #f6f6f6;
	}

	.dial-box {
		width: 686rpx;
		margin: 60rpx auto;
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
	}

	.dial-box .box-item {
		width: 328rpx;
		height: 328rpx;
		margin: 20rpx 0;
		background-color: white;
		position: relative;
	}

	.dial-box .box-item .Image {
		width: 200rpx;
		height: 240rpx;
		position: absolute;
		left: 50%;
		top: 50%;
		transform: translate(-50%, -50%);
	}
</style>