<template>
	<view class="root-view" v-if="stats">
		<view class="top-content" id="test">
			<canvas style="width:100%;height:100%;" canvas-id="shareFrends" @touchstart="touchstart"
				@touchmove="touchmove" @touchend="touchend"></canvas>
		</view>
		<view class="bottom-content">
			<view class="btn-white" @click="clickCancel">取消</view>
			<!-- <view class="btn-white" @click="clickOverturn">翻转</view> -->
			<view class="btn-white" @click="clickSelect">选取</view>
		</view>
	</view>

	<canvas v-if="stats" :style="{ width: devScreenWidth + 'px', height: devScreenHeight + 'px' }"
		canvas-id="shareFrends2"></canvas>
	<!-- #ifdef MP -->
	<!-- 小程序端：负值移出屏幕隐藏（小程序原生画布离屏仍可绘制/读取） -->
	<canvas
		:style="'position:fixed;top:-9999px;left:-9999px;width:' + smallDevScreenWidth + 'px;height:' + smallDevScreenHeight + 'px;'"
		canvas-id="shareFrends3"></canvas>
	<!-- #endif -->
	<!-- #ifndef MP -->
	<!-- App/H5 端：保持在可视区域内，仅用透明度隐藏，避免不绘制；pointer-events 防止遮挡操作 -->
	<canvas
		:style="'position:fixed;left:0;top:0;opacity:0.01;pointer-events:none;width:' + smallDevScreenWidth + 'px;height:' + smallDevScreenHeight + 'px;'"
		canvas-id="shareFrends3"></canvas>
	<!-- #endif -->
</template>

<script lang="ts">
	import { bmpConvert } from "../../../../jieli_sdk/jl_lib/jl_bmpConvert_1.0.0";
	import { veepooBle, veepooFeature } from '../../../../common/index.js'

	var lastTouchPoint = { x: 0, y: 0 };
	var oldDist = 0;
	var eventChannel : WechatMiniprogram.EventChannel;

	export default {
		data() {
			return {
				devScreenWidth: 240,
				devScreenHeight: 280,
				srcImagePath: '',
				ArrayValue: [],
				stats: true,

				smallDevScreenWidth: 172,
				smallDevScreenHeight: 207,
				devSmallBgWidth: 152,
				devSmallBgHeight: 187,
				devScale: 1,

				canvasHeight: 0,
				canvasWidth: 0,
				dpr: 1,
				customType: '',
				screenType: '',
			}
		},

		onLoad(option) {
			// @ts-ignore
			let rawPath = option.imagePath || ''
			try {
				this.imagePath = decodeURIComponent(rawPath)
			} catch (e) {
				this.imagePath = rawPath
			}
			eventChannel = this.getOpenerEventChannel()

			// @ts-ignore
			this.devScreenWidth = parseInt(option.width) || this.devScreenWidth
			// @ts-ignore
			this.devScreenHeight = parseInt(option.height) || this.devScreenHeight

			// 接收 addBg 手动获取后传入的边框/缩略图尺寸
			// @ts-ignore
			if (option.borderW && option.borderH) {
				// @ts-ignore
				this.smallDevScreenWidth = parseInt(option.borderW)
				// @ts-ignore
				this.smallDevScreenHeight = parseInt(option.borderH)
			}
			// @ts-ignore
			if (option.thumbW && option.thumbH) {
				// @ts-ignore
				this.devSmallBgWidth = parseInt(option.thumbW)
				// @ts-ignore
				this.devSmallBgHeight = parseInt(option.thumbH)
			}

			// 屏幕类型：square 方屏/长方形，circle 圆屏，决定外框素材
			// @ts-ignore
			this.screenType = option.screenType ? decodeURIComponent(option.screenType) : ''

			console.log("devScreenWidth : " + this.devScreenWidth);
			console.log("devScreenHeight : " + this.devScreenHeight);
			console.log("[缩略图] 入参尺寸 border=", this.smallDevScreenWidth, "x", this.smallDevScreenHeight,
				" thumbnails=", this.devSmallBgWidth, "x", this.devSmallBgHeight,
				" screenType=", this.screenType)
		},

		onReady() {
			this.screenWidth = uni.getSystemInfoSync().windowWidth;
			this.dpr = uni.getWindowInfo().pixelRatio

			uni.getImageInfo({
				// @ts-ignore
				src: this.imagePath,
				success: (e) => {
					this.baseWidth = e.width
					this.baseHeight = e.height
					this.imgLoad()
				}
			})
		},

		methods: {
			// 订阅 TYPE 46，拿到设备上报的 customDialType
			subscribeDialNotify() {
				const self = this
				try {
					veepooBle.veepooUniAppSDKNotifyMonitorValueChange(function (e : any) {
						if (e && e.type == 46 && e.content) {
							self.customType = e.content.customDialType
							console.log("[缩略图] 收到 customDialType=", self.customType)
						}
					})
				} catch (err) {
					console.warn("[缩略图] 订阅 notify 失败", err)
				}
			},

			// 与 uiStyle 一致：先 readCustomBackground，再 getDialInfo
			getDialInfo() {
				const self = this
				// 步骤一：读取自定义背景信息，设备随后会通过 TYPE 46 上报 customDialType
				try {
					veepooFeature.veepooSendReadCustomBackgroundDailManager({
						type: 2
					})
					console.log("[缩略图] 已发送读取自定义背景")
				} catch (err) {
					console.warn("[缩略图] 读取自定义背景失败", err)
				}

				// 步骤二：等待上报后再获取屏幕信息（与 uiStyle 保持一致：type 直接用 customType）
				setTimeout(() => {
					const type = self.customType
					console.log("[缩略图] customType=", type, " 获取屏幕信息 type=", type)
					try {
						veepooFeature.veepooSendGetCustomDialInfoManager({
							type
						}, function (e : any) {
							console.log("[缩略图] 屏幕信息=》", e)
							if (!e) return
							if (e.resolution && e.resolution.length >= 2) {
								self.devScreenWidth = e.resolution[0]
								self.devScreenHeight = e.resolution[1]
							}
							if (e.border && e.border.length >= 2) {
								self.smallDevScreenWidth = e.border[0]
								self.smallDevScreenHeight = e.border[1]
							}
							if (e.thumbnails && e.thumbnails.length >= 2) {
								self.devSmallBgWidth = e.thumbnails[0]
								self.devSmallBgHeight = e.thumbnails[1]
							}
							console.log("[缩略图] 绘制尺寸 resolution=", self.devScreenWidth, self.devScreenHeight,
								" border=", self.smallDevScreenWidth, self.smallDevScreenHeight,
								" thumbnails=", self.devSmallBgWidth, self.devSmallBgHeight)
						})
					} catch (err : any) {
						console.error("[缩略图] 获取屏幕信息失败", err && err.stack ? err.stack : err)
					}
				}, 800)
			},

			imgLoad() {
				const query = uni.createSelectorQuery();
				query.select('#test').boundingClientRect((res) => {
					console.log("this.canvasWidth " + res.width);

					this.devScale = (0.64 * res.width) / this.devScreenWidth
					this.canvasHeight = res.height / this.devScale
					this.canvasWidth = res.width / this.devScale
					this.boxWidth = this.devScreenWidth
					this.boxHeight = this.devScreenHeight

					if (this.baseHeight > this.baseWidth) {
						this.multiple = this.baseWidth / this.boxWidth
						this.initHeight = this.baseHeight / this.multiple
						this.initWidth = this.boxWidth
						this.transferOffset.x = (this.canvasWidth - this.boxWidth) / 2
						this.transferOffset.y = -(this.initHeight - this.canvasHeight) / 2
					} else {
						this.multiple = this.baseHeight / this.boxHeight
						this.initHeight = this.boxHeight
						this.initWidth = this.baseWidth / this.multiple
						this.transferOffset.x = -(this.initWidth - this.canvasWidth) / 2
						this.transferOffset.y = (this.canvasHeight - this.boxHeight) / 2
					}

					this.scaleHeight = this.initHeight
					this.scaleWidth = this.initWidth
					this.createImage(this.transferOffset)
				}).exec()
			},

			createImage(transfer : { x : number, y : number }) {
				const boxMarginHorizontal = (this.canvasWidth - this.boxWidth) / 2;
				const boxMarginVertical = (this.canvasHeight - this.boxHeight) / 2;
				const ctx = uni.createCanvasContext('shareFrends')

				ctx.scale(this.devScale, this.devScale)
				let translateX = 0
				let translateY = 0
				let rotateAngle = 0

				switch (this.direction) {
					case 0:
						break;
					case 1:
						translateX = 0.5 * (this.canvasWidth - this.canvasHeight)
						translateY = 0.5 * (this.canvasHeight + this.canvasWidth)
						rotateAngle = -90
						break;
					case 2:
						translateX = this.canvasWidth
						translateY = this.canvasHeight
						rotateAngle = -180
						break;
					case 3:
						translateX = 0.5 * (this.canvasHeight + this.canvasWidth)
						translateY = 0.5 * (this.canvasHeight - this.canvasWidth)
						rotateAngle = -270
						break;
					default:
						break;
				}

				ctx.translate(translateX, translateY);
				ctx.rotate(rotateAngle * Math.PI / 180)

				ctx.globalAlpha = 1
				ctx.drawImage(this.imagePath, transfer.x, transfer.y, this.scaleWidth, this.scaleHeight);

				ctx.rotate(-rotateAngle * Math.PI / 180)
				ctx.translate(-translateX, -translateY);

				// 方屏才画矩形参考线，圆屏由圆形遮罩表达裁剪范围
				if (this.screenType !== 'circle') {
					ctx.drawImage('/image/img_bg_line.png', boxMarginHorizontal, boxMarginVertical, this.boxWidth, this.boxHeight);
				}
				ctx.globalAlpha = 0.25
				this._drawCropMask(ctx, boxMarginHorizontal, boxMarginVertical, this.boxWidth, this.boxHeight, '/image/gray.png')
				ctx.draw()
			},

			touchstart(e : WechatMiniprogram.TouchEvent) {
				lastTouchPoint = { x: 0, y: 0 }
				if (e.touches.length > 1) {
					oldDist = this._spacing(e)
					this.lastTouchDetailArray = e.touches
				}
			},

			touchmove(e : WechatMiniprogram.TouchEvent) {
				switch (e.touches.length) {
					case 1:
						if (lastTouchPoint.x == 0 && lastTouchPoint.y == 0) {
							lastTouchPoint.x = e.touches[0].clientX
							lastTouchPoint.y = e.touches[0].clientY
						} else {
							var xOffset = e.touches[0].clientX - lastTouchPoint.x
							var yOffset = e.touches[0].clientY - lastTouchPoint.y
							lastTouchPoint.x = e.touches[0].clientX
							lastTouchPoint.y = e.touches[0].clientY

							switch (this.direction) {
								case 0:
									this.transferOffset.x += xOffset
									this.transferOffset.y += yOffset
									break;
								case 1:
									this.transferOffset.x += -yOffset
									this.transferOffset.y += xOffset
									break;
								case 2:
									this.transferOffset.x += -xOffset
									this.transferOffset.y += -yOffset
									break;
								case 3:
									this.transferOffset.x += yOffset
									this.transferOffset.y += -xOffset
									break;
							}
							this.createImage(this.transferOffset)
						}
						break;

					case 2:
						const dValueX0 = e.touches[0].clientX - this.lastTouchDetailArray[0].clientX
						const dValueY0 = e.touches[0].clientY - this.lastTouchDetailArray[0].clientY
						const dValueX1 = e.touches[1].clientX - this.lastTouchDetailArray[1].clientX
						const dValueY1 = e.touches[1].clientY - this.lastTouchDetailArray[1].clientY
						this.lastTouchDetailArray = e.touches

						const isSameDirectionX = (dValueX0 <= 0 && dValueX1 <= 0) || (dValueX0 >= 0 && dValueX1 >= 0)
						const isSameDirectionY = (dValueY0 <= 0 && dValueY0 <= 0) || (dValueY0 >= 0 && dValueY1 >= 0)
						let type = 1

						if (!((dValueX0 == 0 && dValueY0 == 0) || (dValueX1 == 0 && dValueY1 == 0)) && isSameDirectionX && isSameDirectionY) {
							type = 0
						}

						if (type == 1) {
							let distance = this._spacing(e);
							let distanceDiff = distance - oldDist;
							let newScale = this.scale + 0.0005 * distanceDiff;

							if (newScale >= this.multiple && this.multiple > 2) {
								newScale = this.multiple;
							} else if (this.multiple < 2 && newScale >= 2) {
								newScale = 2;
							}
							if (newScale <= 1) {
								newScale = 1;
							}

							this.scale = newScale
							this.scaleWidth = newScale * this.initWidth;
							this.scaleHeight = newScale * this.initHeight;
							this.createImage(this.transferOffset)
						} else {
							let xOffset = Math.abs(dValueX0) > Math.abs(dValueX1) ? dValueX0 : dValueX1
							let yOffset = Math.abs(dValueY0) > Math.abs(dValueY1) ? dValueY0 : dValueY1

							switch (this.direction) {
								case 0:
									this.transferOffset.x += xOffset
									this.transferOffset.y += yOffset
									break;
								case 1:
									this.transferOffset.x += -yOffset
									this.transferOffset.y += xOffset
									break;
								case 2:
									this.transferOffset.x += -xOffset
									this.transferOffset.y += -yOffset
									break;
								case 3:
									this.transferOffset.x += yOffset
									this.transferOffset.y += -xOffset
									break;
							}
							this.createImage(this.transferOffset)
						}
						break;
				}
			},

			touchend(_e : WechatMiniprogram.BaseEvent) { },

			clickCancel(_e : WechatMiniprogram.BaseEvent) {
				uni.navigateBack()
			},

			clickOverturn() {
				this.direction = (this.direction + 1) % 4
				this.createImage(this.transferOffset)
			},

			clickSelect() {
				let self = this
				const transfer = this.transferOffset
				const boxMarginHorizontal = (this.canvasWidth - this.boxWidth) / 2
				const boxMarginVertical = (this.canvasHeight - this.boxHeight) / 2
				const ctx = uni.createCanvasContext('shareFrends')

				ctx.scale(this.devScale, this.devScale)
				let translateX = 0
				let translateY = 0
				let rotateAngle = 0

				switch (this.direction) {
					case 0: break;
					case 1:
						translateX = 0.5 * (this.canvasWidth - this.canvasHeight)
						translateY = 0.5 * (this.canvasHeight + this.canvasWidth)
						rotateAngle = -90
						break;
					case 2:
						translateX = this.canvasWidth
						translateY = this.canvasHeight
						rotateAngle = -180
						break;
					case 3:
						translateX = 0.5 * (this.canvasHeight + this.canvasWidth)
						translateY = 0.5 * (this.canvasHeight - this.canvasWidth)
						rotateAngle = -270
						break;
				}

				ctx.translate(translateX, translateY);
				ctx.rotate(rotateAngle * Math.PI / 180)
				ctx.globalAlpha = 1
				ctx.drawImage(this.imagePath, transfer.x, transfer.y, this.scaleWidth, this.scaleHeight);

				ctx.rotate(-rotateAngle * Math.PI / 180)
				ctx.translate(-translateX, -translateY);

				this._drawCropMask(ctx, boxMarginHorizontal, boxMarginVertical, this.boxWidth, this.boxHeight, '/image/black.png')
				ctx.draw()

				let translateX2 = 0
				let translateY2 = 0
				let rotateAngle2 = 0

				switch (this.direction) {
					case 0: break;
					case 1:
						translateX2 = 0.5 * (this.devScreenWidth - this.devScreenHeight)
						translateY2 = 0.5 * (this.devScreenHeight + this.devScreenWidth)
						rotateAngle2 = -90
						break;
					case 2:
						translateX2 = this.devScreenWidth
						translateY2 = this.devScreenHeight
						rotateAngle2 = -180
						break;
					case 3:
						translateX2 = 0.5 * (this.devScreenHeight + this.devScreenWidth)
						translateY2 = 0.5 * (this.devScreenHeight - this.devScreenWidth)
						rotateAngle2 = -270
						break;
				}

				const ctx2 = uni.createCanvasContext('shareFrends2')
				ctx2.scale(this.devScale, this.devScale)
				ctx2.translate(translateX2, translateY2);
				ctx2.rotate(rotateAngle2 * Math.PI / 180)

				switch (this.direction) {
					case 0:
						ctx2.drawImage(this.imagePath, ((transfer.x - boxMarginHorizontal) / this.devScale), ((transfer.y - boxMarginVertical) / this.devScale), (this.scaleWidth / this.devScale), (this.scaleHeight / this.devScale));
						break;
					case 1:
						ctx2.drawImage(this.imagePath, (transfer.x / this.devScale), 0, (this.scaleWidth / this.devScale), (this.scaleHeight / this.devScale));
						break;
					default:
						ctx2.drawImage(this.imagePath, (transfer.x / this.devScale), (transfer.y / this.devScale), (this.scaleWidth / this.devScale), (this.scaleHeight / this.devScale));
						break;
				}
				ctx2.draw()

				setTimeout(() => {
					let arr : any = []

					uni.canvasGetImageData({
						canvasId: 'shareFrends2',
						x: 0,
						y: 0,
						width: this.devScreenWidth,
						height: this.devScreenHeight,
						success: (res) => {
							const tempData = res.data
							const data = new Uint8Array(tempData.byteLength)
							for (let index = 0; index < tempData.byteLength; index += 4) {
								const r = tempData[index];
								const g = tempData[index + 1];
								const b = tempData[index + 2];
								const a = tempData[index + 3];
								data[index] = b
								data[index + 1] = g
								data[index + 2] = r
								data[index + 3] = a
							}
							// 圆屏：把圆外像素涂黑，保证背景图本身也是圆形
							const st = String(this.screenType || '').trim().toLowerCase()
							if (st.indexOf('circle') >= 0) {
								const W = this.devScreenWidth
								const H = this.devScreenHeight
								const cx = W / 2
								const cy = H / 2
								const rr = Math.min(W, H) / 2
								let masked = 0
								for (let y = 0; y < H; y++) {
									for (let x = 0; x < W; x++) {
										const ddx = x + 0.5 - cx
										const ddy = y + 0.5 - cy
										if (ddx * ddx + ddy * ddy > rr * rr) {
											const i = (y * W + x) * 4
											data[i] = 0
											data[i + 1] = 0
											data[i + 2] = 0
											data[i + 3] = 255
											masked++
										}
									}
								}
								console.log("[背景图] 圆屏遮罩完成 直径=", Math.min(W, H), " 涂黑像素=", masked)
							}
							let val = {
								data2: data,
								devScreenWidth: this.devScreenWidth,
								devScreenHeight: this.devScreenHeight
							}
							arr[0] = val
						},
						fail: (error) => {
							console.error("canvasGetImageData fail :", error);
						}
					})

					uni.canvasToTempFilePath({
						canvasId: 'shareFrends2',
						x: 0,
						y: 0,
						width: this.devScreenWidth,
						height: this.devScreenHeight,
						// 内容按缩略图（thumbnails）尺寸导出，外框按 border 尺寸合成
						destWidth: this.devSmallBgWidth,
						destHeight: this.devSmallBgHeight,
						success(res) {
							console.log("[缩略图] shareFrends2 导出成功=", res.tempFilePath)
							let pic = res.tempFilePath
							// 圆屏用 666.png，方屏/长方形用 555.png（screenType 做兼容匹配）
							const rawType = String(self.screenType || '').trim().toLowerCase()
							const framePath = rawType.indexOf('circle') >= 0 ? '/image/666.png' : '/image/555.png'
							console.log("[缩略图] screenType 原始=", self.screenType, " 归一化=", rawType, " 外框=", framePath)
							self.frame(framePath, pic, arr)
						},
						fail: (error) => {
							console.error("canvasToTempFilePath fail :", error);
						}
					})
				}, 150);
			},

			// ====================== 这里是修复后的核心方法 ======================
			// 按“外框 border + 缩略图 thumbnails”合成：内容缩到 thumbnails 居中，外框铺满 border 并在上层
			frame(back : string, pic : string, arr : any) {
				const self = this
				// 外框（border）尺寸
				const w = Math.floor(this.smallDevScreenWidth)
				const h = Math.floor(this.smallDevScreenHeight)
				// 内容（thumbnails）尺寸
				const tw = Math.floor(this.devSmallBgWidth)
				const th = Math.floor(this.devSmallBgHeight)
				// 内容在 border 内居中
				const dx = Math.round((w - tw) / 2)
				const dy = Math.round((h - th) / 2)

				console.log("[缩略图] 开始合成 border=", w, "x", h, " thumbnails=", tw, "x", th,
					" 内容位置=", dx, ",", dy, " 外框=", back, " 内容=", pic)

				const ctx = uni.createCanvasContext('shareFrends3')
				ctx.clearRect(0, 0, w, h)
				const st = String(this.screenType || '').trim().toLowerCase()
				const isCircle = st.indexOf('circle') >= 0
				if (isCircle) {
					// 圆屏：先整块铺黑，保证圆外不会出现方角/透明边
					ctx.setFillStyle('#000000')
					ctx.fillRect(0, 0, w, h)
					// 再把内容裁剪成圆形并铺满整个圆形区域
					ctx.save()
					ctx.beginPath()
					ctx.arc(w / 2, h / 2, Math.min(w, h) / 2, 0, Math.PI * 2)
					ctx.clip()
					ctx.drawImage(pic, 0, 0, w, h)
					ctx.restore()
					console.log("[缩略图] 圆屏合成 直径=", Math.min(w, h), " 外框=", back)
				} else {
					// 方屏/长方形：内容按 thumbnails 尺寸居中放置
					ctx.drawImage(pic, dx, dy, tw, th)
				}

				// 上层：按设备边框大小缩放外框素材
				const FRAME_BASE_W = 172
				const FRAME_BASE_H = 207
				const frameScaleX = w / FRAME_BASE_W
				const frameScaleY = h / FRAME_BASE_H
				console.log("[缩略图] 外框缩放 素材=", back, " 原尺寸=", FRAME_BASE_W, "x", FRAME_BASE_H,
					" 目标边框=", w, "x", h,
					" scaleX=", frameScaleX.toFixed(3), " scaleY=", frameScaleY.toFixed(3))
				ctx.drawImage(back, 0, 0, FRAME_BASE_W * frameScaleX, FRAME_BASE_H * frameScaleY)

				let readStarted = false
				const readPixels = () => {
					if (readStarted) return
					readStarted = true
					console.log("[缩略图] 开始读取像素", w, h)
					uni.canvasGetImageData({
						canvasId: 'shareFrends3',
						x: 0,
						y: 0,
						width: w,
						height: h,
						success: (res) => {
							const tempData = res.data
							const data = new Uint8Array(tempData.byteLength)
							let sum = 0
							for (let index = 0; index < tempData.byteLength; index += 4) {
								const r = tempData[index]
								const g = tempData[index + 1]
								const b = tempData[index + 2]
								const a = tempData[index + 3]
								data[index] = b
								data[index + 1] = g
								data[index + 2] = r
								data[index + 3] = a
								sum += r + g + b
							}
							const pixelCount = tempData.byteLength / 4
							// 取样四角与中心，判断外框是否真的合成上去了（外框边缘应为深色/黑色）
							const px = (x : number, y : number) => {
								const i = (y * w + x) * 4
								return [tempData[i], tempData[i + 1], tempData[i + 2]]
							}
							console.log("[缩略图] 边缘取样 左上=", px(2, 2), " 右上=", px(w - 3, 2),
								" 左下=", px(2, h - 3), " 右下=", px(w - 3, h - 3),
								" 中心=", px(Math.floor(w / 2), Math.floor(h / 2)))
							console.log("[缩略图] 像素长度=", data.byteLength,
								" 平均亮度=", pixelCount ? (sum / (pixelCount * 3)).toFixed(1) : 0)

							if (!data.byteLength) {
								console.error("[缩略图] 读取到的像素为空，画布未渲染")
								uni.showToast({ title: "缩略图生成失败", icon: "none" })
								return
							}

							arr[1] = {
								data1: data,
								smallDevScreenWidth: w,
								smallDevScreenHeight: h
							}
							self._bmpConvert(arr)
						},
						fail: (error) => {
							console.error("[缩略图] canvasGetImageData 失败", error)
							uni.showToast({ title: "缩略图生成失败", icon: "none" })
						}
					})
				}

				ctx.draw(false, () => {
					console.log("[缩略图] draw 回调触发")
					// 等绘制真正上屏后再取像素
					setTimeout(readPixels, 120)
				})
				// 兜底：个别平台 draw 回调不触发，超时后强制读取，避免卡住不返回
				setTimeout(() => {
					if (!readStarted) {
						console.warn("[缩略图] draw 回调超时，强制读取像素")
						readPixels()
					}
				}, 1000)
			},

			// 裁剪遮罩：方屏/长方形用四块矩形遮罩；圆屏用整屏填充 + 圆形挖洞
			_drawCropMask(ctx : any, marginH : number, marginV : number, boxW : number, boxH : number, maskImage : string) {
				const W = this.canvasWidth
				const H = this.canvasHeight
				console.log("[裁剪] 遮罩 screenType=", this.screenType, " W=", W, " H=", H,
					" margin=", marginH, ",", marginV, " box=", boxW, "x", boxH)
				if (this.screenType === 'circle') {
					const cx = marginH + boxW / 2
					const cy = marginV + boxH / 2
					const r = Math.min(boxW, boxH) / 2
					// 不用 ctx.rect，改用 moveTo/lineTo，兼容性更好
					ctx.beginPath()
					ctx.moveTo(0, 0)
					ctx.lineTo(W, 0)
					ctx.lineTo(W, H)
					ctx.lineTo(0, H)
					ctx.lineTo(0, 0)
					// 逆时针圆形成“洞”，只遮住圆外区域
					ctx.moveTo(cx + r, cy)
					ctx.arc(cx, cy, r, 0, Math.PI * 2, true)
					ctx.closePath()
					ctx.setFillStyle('#000000')
					ctx.fill()
					return
				}
				const rightW = Math.max(0, W - (marginH + boxW))
				ctx.drawImage(maskImage, 0, 0, W, marginV)
				ctx.drawImage(maskImage, 0, marginV, marginH, boxH)
				ctx.drawImage(maskImage, marginH + boxW, marginV, rightW, boxH)
				ctx.drawImage(maskImage, 0, marginV + boxH, W, marginV)
			},

			_bmpConvert(val : any) {
				let self = this;
				let obj : any = {}

				val.forEach((item : any) => {
					if (item.data1) {
						const result1 = bmpConvert(1, item.data1, Math.floor(item.smallDevScreenWidth), Math.floor(item.smallDevScreenHeight))
						obj.data1 = result1
						console.log("[缩略图] BMP转换结果长度=", result1 ? result1.byteLength : 0,
							" 输入像素长度=", item.data1.byteLength)
					} else {
						const result2 = bmpConvert(1, item.data2, Math.floor(item.devScreenWidth), Math.floor(item.devScreenHeight))
						obj.data2 = result2
						console.log("[背景图] BMP转换结果长度=", result2 ? result2.byteLength : 0,
							" 输入像素长度=", item.data2 ? item.data2.byteLength : 0)
					}
				})

				if (!obj.data1 || !obj.data1.byteLength) {
					console.error("[缩略图] 生成的数据为空，取消回传（停留在当前页可重试）")
					uni.showToast({ title: "缩略图生成失败", icon: "none" })
					return
				}

				// 成功后才隐藏画布并返回，失败时保持页面可见以便重试
				self.stats = false
				eventChannel.emit('onDialBgData', { data: obj });
				uni.navigateBack()
			},

			_spacing(event : WechatMiniprogram.TouchEvent) {
				var x = event.touches[0].clientX - event.touches[1].clientX;
				var y = event.touches[0].clientY - event.touches[1].clientY;
				return Math.sqrt(x * x + y * y);
			}
		},

		created() {
			this.ni = 0
			this.direction = 0
			this.imagePath = ''
			this.transferOffset = { x: 0, y: 0 }
			this.scale = 1
			this.screenWidth = 100
			this.multiple = 1
			this.baseWidth = 100
			this.baseHeight = 100
			this.initWidth = 100
			this.initHeight = 100
			this.scaleWidth = 100
			this.scaleHeight = 100
			this.boxWidth = 100
			this.boxHeight = 100
			this.lastTouchDetailArray = []
		}
	}
</script>

<style>
	.root-view {
		display: flex;
		height: 100%;
		width: 100%;
		flex-direction: column;
	}

	.top-content {
		position: relative;
		flex: 1;
	}

	#select-box {
		width: 480rpx;
		height: 480rpx;
	}

	.bottom-content {
		display: flex;
		flex-direction: row;
		height: 204rpx;
		width: 100%;
		align-items: center;
		justify-content: space-between;
		background: #131313;
	}

	.btn-white {
		font-size: 36rpx;
		font-family: PingFangSC-Medium, PingFang SC;
		font-weight: 500;
		color: #FFFFFF;
		line-height: 50rpx;
		margin-left: 40rpx;
		margin-right: 40rpx;
	}

	.imageScroll {
		width: 100%;
		height: 430rpx;
		position: fixed;
		background-color: #f0f1f3;
	}

	.img {
		display: block;
		background-color: #f0f1f3;
		text-align: center;
	}
</style>