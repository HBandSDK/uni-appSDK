<template>
	<view class="box">
		<view class="header">
			<text class="header-title">FM17 ECG 原始波形</text>
		</view>

		<!-- 实时数据 -->
		<view class="card">
			<view class="card-title">实时数据</view>
			<view class="data-grid">
				<view class="data-item">
					<text class="data-label">手环状态</text>
					<text
						class="data-value">{{device.content.wristbandStatus !== undefined ? device.content.wristbandStatus : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">导联佩戴</text>
					<text
						class="data-value">{{device.content.wearStatus !== undefined ? device.content.wearStatus : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">HR1每秒</text>
					<text
						class="data-value">{{device.content.HR1PerSecond !== undefined ? device.content.HR1PerSecond : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">HR2每分钟</text>
					<text
						class="data-value">{{device.content.HR2PerMinute !== undefined ? device.content.HR2PerMinute : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">Hrv每秒</text>
					<text class="data-value">{{device.content.Hrv !== undefined ? device.content.Hrv : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">RR1每秒</text>
					<text
						class="data-value">{{device.content.RR1PerSecond !== undefined ? device.content.RR1PerSecond : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">RR2每6秒</text>
					<text
						class="data-value">{{device.content.RR2Per6Second !== undefined ? device.content.RR2Per6Second : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">BR1每秒</text>
					<text
						class="data-value">{{device.content.BR2PerSecond !== undefined ? device.content.BR2PerSecond : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">BR2每分钟</text>
					<text
						class="data-value">{{device.content.BR2PerMinute !== undefined ? device.content.BR2PerMinute : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">M_ID</text>
					<text class="data-value">{{device.content.M_ID !== undefined ? device.content.M_ID : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">QTC</text>
					<text class="data-value">{{device.content.QTC !== undefined ? device.content.QTC : '--'}}</text>
				</view>
				<view class="data-item">
					<text class="data-label">PWV</text>
					<text class="data-value">{{device.content.PWV !== undefined ? device.content.PWV : '--'}}</text>
				</view>
			</view>
		</view>

		<view class="ecg-item">测试进度：{{device && device.progress ? device.progress : 0}}%</view>

		<view class="btn-group">
			<button class="btn" @click="start">开启测试</button>
			<button class="btn btn-stop" @click="stop">关闭测试</button>
			<button class="btn btn-clear" @click="clear">清空</button>
		</view>

		<view class="card">
			<view class="card-title">原始波形数据（{{ rawList.length }} 包）</view>
			<view class="raw-item" v-for="item in rawList" :key="item.index">
				<text class="raw-head">#{{ item.index }}（{{ item.len }} 字节）</text>
				<text class="raw-hex">{{ item.hex }}</text>
			</view>
			<view class="empty" v-if="rawList.length === 0">暂无数据</view>
			<view class="error" v-if="errorText">{{ errorText }}</view>
		</view>
	</view>
</template>

<script>
	import {
		veepooBle,
		veepooFeature
	} from '../../common/index.js'

	export default {
		data() {
			return {
				device: {
					progress: 0,
					content: {}
				},
				rawList: [],
				errorText: ''
			}
		},
		onShow() {
			if (!this._monitorRegistered) {
				this._monitorRegistered = true
				this.notifyMonitorValueChange()
			}
		},
		methods: {
			start() {
				this.rawList = []
				this.errorText = ''
				veepooFeature.veepooSendECGmeasureFM17StartDataManager()
				const self = this
				setTimeout(function() {
					self.subscribe()
				}, 500)
			},
			stop() {
				veepooFeature.veepooSendECGmeasureFM17StopDataManager()
			},
			notifyMonitorValueChange() {
				const self = this
				veepooBle.veepooUniAppSDKNotifyMonitorValueChange(function(e) {
					if (!e || e.errMsg) return
					if (e.name == 'ecg测量') {
						self.device = e
					}
				})
			},
			// FM17 原始波形
			subscribe() {
				const self = this
				veepooBle.veepooUniAppSDKNotifyECGFM17ValueChange(function(e) {
					if (e && e.errMsg) {
						self.errorText = '订阅失败：' + e.errMsg
						return
					}
					let content = (e && e.content) || []
					self.rawList.push({
						index: self.rawList.length + 1,
						len: content.length,
						hex: content.join(' ')
					})
				})
			},
			clear() {
				this.rawList = []
				this.errorText = ''
			}
		}
	}
</script>

<style>
	.box {
		padding: 30rpx;
	}

	.header {
		text-align: center;
		padding: 20rpx 0 30rpx;
	}

	.header-title {
		font-size: 36rpx;
		font-weight: bold;
		color: #333;
	}

	.card {
		background: #fff;
		border-radius: 16rpx;
		padding: 24rpx;
		margin-bottom: 24rpx;
		box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.06);
	}

	.card-title {
		font-size: 30rpx;
		font-weight: bold;
		color: #333;
		margin-bottom: 20rpx;
	}

	.data-grid {
		display: flex;
		flex-wrap: wrap;
	}

	.data-item {
		width: 33.33%;
		padding: 12rpx 0;
		display: flex;
		flex-direction: column;
	}

	.data-label {
		font-size: 24rpx;
		color: #999;
		margin-bottom: 6rpx;
	}

	.data-value {
		font-size: 28rpx;
		color: #333;
		font-weight: 500;
	}

	.ecg-item {
		line-height: 80rpx;
		font-size: 28rpx;
		color: #666;
		text-align: center;
	}

	.btn-group {
		display: flex;
		gap: 16rpx;
		margin: 30rpx 0;
	}

	.btn {
		flex: 1;
		background-color: #00b0fb;
		color: #fff;
		border-radius: 12rpx;
		font-size: 26rpx;
	}

	.btn-stop {
		background-color: #ff6b6b;
	}

	.btn-clear {
		background-color: #999;
	}

	.raw-item {
		display: flex;
		flex-direction: column;
		border-bottom: 1px solid #f2f2f2;
		padding: 10rpx 0;
	}

	.raw-head {
		font-size: 22rpx;
		color: #999;
		margin-bottom: 4rpx;
	}

	.raw-hex {
		font-size: 22rpx;
		color: #333;
		word-break: break-all;
		line-height: 34rpx;
	}

	.empty {
		font-size: 24rpx;
		color: #999;
	}

	.error {
		font-size: 24rpx;
		color: #ff6b6b;
		margin-top: 12rpx;
	}
</style>