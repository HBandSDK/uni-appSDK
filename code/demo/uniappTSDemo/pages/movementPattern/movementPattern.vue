<template>
	<view class="box">

		<view class="mode">
			<text>运动模式：</text>
			<picker :range="sportModes" range-key="label" :value="sportModeIndex" @change="onSportModeChange">
				<view class="mode-value">{{ sportModes[sportModeIndex].label }}</view>
			</picker>
		</view>

		<view class="box-btn"><button @click="d5('start')">开启运动模式</button></view>
		<view class="box-btn"><button @click="d5('stop')">关闭运动模式</button></view>
		<view class="box-btn"><button @click="d5('read')">读取运动模式</button></view>
		<view class="tip" v-if="d5Text">{{ d5Text }}</view>

		<view class="crc">
			<view>CRC0: {{ crcData.CRC0 }}</view>
			<view>CRC1: {{ crcData.CRC1 }}</view>
			<view>CRC2: {{ crcData.CRC2 }}</view>
		</view>

		<view class="box-btn"><button @click="readCrc">读取运动模式校验值</button></view>
		<view class="box-btn" v-if="crcData.CRC0"><button @click="readData(1)">读取CRC0模式数据</button></view>
		<view class="box-btn" v-if="crcData.CRC1"><button @click="readData(2)">读取CRC1模式数据</button></view>
		<view class="box-btn" v-if="crcData.CRC2"><button @click="readData(3)">读取CRC2模式数据</button></view>

		<view class="progress" v-if="progressText">{{ progressText }}</view>

		<view class="panel" v-if="exerciseData.head">
			<view>运动类型：{{ sportTypeText }}</view>
			<view>开始时间：{{ exerciseData.head.startTime }}</view>
			<view>结束时间：{{ exerciseData.head.endTime }}</view>
			<view v-if="movementData.duration !== undefined">运动时长：{{ movementData.duration }} 秒</view>
			<view>总计步：{{ movementData.allStep }}</view>
			<view>总距离：{{ movementData.allDistance }}</view>
			<view>总卡路里：{{ movementData.allCalories }}</view>
			<view>总运动量：{{ movementData.allMovement }}</view>
			<view>记录条数：{{ movementData.recordCnt }}</view>
			<view v-if="movementData.pauseTimes !== undefined">暂停次数：{{ movementData.pauseTimes }}</view>
			<view>CRC：{{ movementData.crc }}</view>
		</view>

		<view class="list" v-if="exerciseData.data && exerciseData.data.length">
			<view class="row head-row">
				<text class="col">#</text>
				<text class="col">心率</text>
				<text class="col">步数</text>
				<text class="col">距离</text>
				<text class="col">卡路里</text>
				<text class="col">暂停</text>
			</view>
			<view class="row" v-for="(item, index) in exerciseData.data" :key="index">
				<text class="col">{{ index + 1 }}</text>
				<text class="col">{{ item.heartRate }}</text>
				<text class="col">{{ item.step }}</text>
				<text class="col">{{ item.distance }}</text>
				<text class="col">{{ item.calories }}</text>
				<text class="col">{{ item.pause }}</text>
			</view>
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
				crcData: {},
				exerciseData: {},
				progressText: '',
				d5Text: '',
				sportModeIndex: 0,
				// 常用运动模式，完整列表见文档sportType枚举表格 0~188
				sportModes: [{
					label: '跑步（通用）',
					value: 0
				}, {
					label: '户外跑步',
					value: 1
				}, {
					label: '户外步行',
					value: 2
				}, {
					label: '室内跑步',
					value: 3
				}, {
					label: '室内步行',
					value: 4
				}, {
					label: '徒步',
					value: 5
				}, {
					label: '户外骑行',
					value: 7
				}, {
					label: '室内骑行',
					value: 8
				}, {
					label: '游泳',
					value: 12
				}, {
					label: '跳绳',
					value: 15
				}, {
					label: '瑜伽',
					value: 16
				}, {
					label: '马拉松',
					value: 45
				}]
			}
		},
		computed: {
			movementData() {
				return (this.exerciseData.head && this.exerciseData.head.movementData) || {}
			},
			// 新结构返回枚举字符串，旧结构返回数字，两种都兼容
			sportTypeText() {
				let value = this.movementData.sportType
				if (value === undefined || value === null || value === '') {
					return '--'
				}
				return typeof value === 'string' ? value : ('类型 ' + value)
			}
		},
		onShow() {
			this.notifyMonitorValueChange()
		},
		methods: {
			// 开启 / 关闭 / 读取，只有开启时携带运动模式类型
			d5(switchType) {
				let value = {
					switch: switchType
				}
				if (switchType == 'start') {
					value.sportType = this.sportModes[this.sportModeIndex].value
				}
				veepooFeature.veepooSendAppStartMovementPatternD5DataManager(value)
			},
			onSportModeChange(e) {
				this.sportModeIndex = Number(e.detail.value)
			},
			//读取三个运动数据的 CRC
			readCrc() {
				veepooFeature.veepooSendAppStartMovementPatternD3DataManager()
			},
			// 按模块读取运动数据，module 1/2/3
			readData(module) {
				this.exerciseData = {}
				this.progressText = '读取中：0%'
				veepooFeature.veepooSendReadMovementPatternD4DataManager({
					module
				})
			},
			notifyMonitorValueChange() {
				let self = this
				veepooBle.veepooUniAppSDKNotifyMonitorValueChange(function(e) {
					console.log('运动模式数据：', e)
					if (!e) return
					if (e.type == 14) {
						// 运动数据 CRC
						self.crcData = e.content || {}
					} else if (e.type == 15) {
						// 开启 / 关闭 / 读取 运动模式，以及设备主动上报
						if (e.content && e.content.duration !== undefined) {
							// 设备主动上报：时长、步数、步频、心率、卡路里
							self.d5Text = e.name + '：时长 ' + e.content.duration + ' 秒' +
								'，步数 ' + e.content.steps +
								'，步频 ' + e.content.pace +
								'，心率 ' + e.content.heartRate +
								'，卡路里 ' + e.content.calories
						} else {
							let status = e.status || (e.content && e.content.status) || ''
							self.d5Text = e.name + (status ? '：' + status : '')
						}
					} else if (e.type == 16) {
						if (e.content) {
							// 最后一包：完整数据
							self.progressText = ''
							self.exerciseData = e.content
						} else {
							// 进度包
							self.progressText = '读取中：' + (e.Progress || 0) + '%'
						}
					}
				})
			},
		}
	}
</script>

<style>
	.box {
		padding: 20rpx;
	}

	.box-btn {
		margin: 20rpx auto;
	}

	.mode {
		display: flex;
		align-items: center;
		margin: 20rpx 0;
	}

	.mode-value {
		min-width: 240rpx;
		padding: 10rpx 20rpx;
		border: 1px solid #ddd;
		border-radius: 8rpx;
	}

	.crc {
		margin: 30rpx 0;
	}

	.tip,
	.progress {
		margin: 10rpx 0;
		color: #666;
	}

	.panel {
		margin: 20rpx 0;
		padding: 20rpx;
		border: 1px solid #ddd;
		border-radius: 8rpx;
		line-height: 44rpx;
	}

	.list {
		margin-top: 20rpx;
	}

	.row {
		display: flex;
		border-bottom: 1px solid #eee;
		padding: 10rpx 0;
	}

	.head-row {
		font-weight: bold;
		background: #f7f7f7;
	}

	.col {
		flex: 1;
		text-align: center;
		font-size: 24rpx;
	}
</style>