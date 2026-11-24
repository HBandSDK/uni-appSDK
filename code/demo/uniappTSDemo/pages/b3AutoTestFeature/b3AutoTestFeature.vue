<template>
	<view class="box">
		<!-- 示例一：科学睡眠（脉率） -->
		<view class="section-title">示例一：开启科学睡眠（脉率）</view>
		<view class="tip">开启脉率即开启科学睡眠：检测间隔固定为 0，开始时间与结束时间相等，形成连续 24 小时。</view>
		<view class="row">
			<text class="label">科学睡眠</text>
			<switch :checked="sleepChecked" @change="sleepChange" />
		</view>
		<button class="btn-single" @click="sleepSetup">开始设置</button>

		<!-- 示例二：通用自动测量 -->
		<view class="section-title">示例二：通用自动测量</view>
		<view class="row">
			<text class="label">功能类型</text>
			<picker class="value-wrap" :range="typeNames" :value="index" @change="bindPickerChange">
				<view class="value">{{ typeNames[index] }}</view>
			</picker>
		</view>

		<view class="row">
			<text class="label">检测间隔（分钟）</text>
			<picker class="value-wrap" :range="intervalList" :value="intervalIndex" @change="bindIntervalChange">
				<view class="value">{{ intervalList[intervalIndex] }}</view>
			</picker>
		</view>

		<view class="row">
			<text class="label">开始时间</text>
			<picker class="value-wrap" mode="time" :value="startTime" @change="bindStartTimeChange">
				<view class="value">{{ startTime }}</view>
			</picker>
		</view>

		<view class="row">
			<text class="label">结束时间</text>
			<picker class="value-wrap" mode="time" :value="stopTime" @change="bindEndTimeChange">
				<view class="value">{{ stopTime }}</view>
			</picker>
		</view>

		<view class="row">
			<text class="label">开关</text>
			<switch :checked="switch2Checked" @change="switch2Change" />
		</view>

		<view class="btn-group">
			<button class="btn" @click="startRead">开始读取</button>
			<button class="btn" @click="startSetup">开始设置</button>
		</view>

		<!-- 读取结果 -->
		<view v-if="readList.length > 0" class="result-box">
			<view class="section-title">读取结果</view>
			<view v-for="(item, i) in readList" :key="i" class="result-item">
				<view class="result-line">功能：{{ item.name }}</view>
				<view class="result-line">开关：{{ item.on ? '开启' : '关闭' }}</view>
				<view class="result-line">检测间隔：{{ item.interval }} 分钟</view>
				<view class="result-line">时间段：{{ item.start }} ~ {{ item.stop }}</view>
			</view>
		</view>
	</view>
</template>

<script>
	import {
		veepooBle,
		veepooFeature
	} from '../../common/index.js'

	// 功能类型：0 脉率、1 血压、2 血糖、3 压力、4 血氧、5 体温、6 洛伦兹散点图、7 HRV、8 血液成分
	const TYPE_NAMES = ['脉率(心率、科学睡眠)', '血压', '血糖', '压力', '血氧', '体温', '洛伦兹散点图', 'HRV', '血液成分']

	export default {
		data() {
			return {
				typeNames: TYPE_NAMES,
				index: 0,
				intervalList: [5, 10, 30, 60, 120, 180], // 检测间隔，单位：分钟
				intervalIndex: 3, // 默认 60 分钟
				startTime: '00:00',
				stopTime: '00:00',
				sleepChecked: false, // 科学睡眠（脉率）开关
				switch2Checked: false,
				readList: []
			}
		},

		onShow() {
			this.notifyMonitorValueChange();
		},

		methods: {
			switch2Change(e) {
				this.switch2Checked = e.detail.value
			},

			bindPickerChange(e) {
				this.index = Number(e.detail.value)
			},

			bindIntervalChange(e) {
				this.intervalIndex = Number(e.detail.value)
			},

			bindStartTimeChange(e) {
				this.startTime = e.detail.value
			},

			bindEndTimeChange(e) {
				this.stopTime = e.detail.value
			},

			// 科学睡眠：开关只控制开启/关闭，点击按钮才下发
			sleepChange(e) {
				this.sleepChecked = e.detail.value
			},

			// 关键：检测间隔必须为 0，开始时间与结束时间必须相等（连续 24 小时）
			sleepSetup() {
				veepooFeature.veepooSendSetupB3AutoTestFeatureDataManager({
					"p_protocol_type": 0, // 不可修改
					"p_fun_type_content": 0, // 0 = 脉率，开启脉率即开启科学睡眠
					"p_fun_switch": this.sleepChecked ? 1 : 0, // 1 开启 0 关闭
					"p_step_unit": 30,
					"p_time_slot_modify": 1, // 不可修改
					"p_time_interval_modify": 1, // 不可修改
					"p_support_time_slot": {
						"startTime": "00:00",
						"stopTime": "00:00"
					},
					"p_meas_inv": 0, // 科学睡眠检测间隔必须为 0
					"p_cur_time_slot": {
						"startTime": "00:00",
						"stopTime": "00:00"
					}
				})
			},

			startRead() {
				console.log('开始读取自动测量功能');
				veepooFeature.veepooSendReadB3AutoTestFeatureDataManager();
			},

			startSetup() {
				veepooFeature.veepooSendSetupB3AutoTestFeatureDataManager({
					"p_protocol_type": 0, // 不可修改
					"p_fun_type_content": this.index, // 功能类型 0~8
					"p_fun_switch": this.switch2Checked ? 1 : 0, // 0 关闭 1 开启
					"p_step_unit": 30, // 支持最小的步进，分
					"p_time_slot_modify": 1, // 不可修改
					"p_time_interval_modify": 1, // 不可修改
					"p_support_time_slot": {
						"startTime": "00:00",
						"stopTime": "00:00"
					},
					"p_meas_inv": this.intervalList[this.intervalIndex], // 测量间隔
					"p_cur_time_slot": {
						"startTime": this.startTime,
						"stopTime": this.stopTime
					}
				})
			},

			notifyMonitorValueChange() {
				const self = this
				veepooBle.veepooUniAppSDKNotifyMonitorValueChange(function(e) {
					console.log('监听蓝牙回调=>', e)
					if (!e || e.type != 54) return
					// control：1 设置 2 读取；未返回时按读取处理
					if (e.control != undefined && e.control != 2) return
					const content = e.content
					const list = Array.isArray(content) ? content : (content ? [content] : [])
					self.readList = list.map(function(item) {
						const type = Number(item.p_fun_type_content)
						const slot = item.p_cur_time_slot || {}
						return {
							name: self.typeNames[type] || ('类型' + (isNaN(type) ? '未知' : type)),
							on: item.p_fun_switch == 1,
							interval: item.p_meas_inv,
							start: slot.startTime || '--',
							stop: slot.stopTime || '--'
						}
					})
				})
			},
		}
	}
</script>

<style>
	.box {
		margin: 50rpx;
	}

	.section-title {
		font-size: 32rpx;
		font-weight: bold;
		margin-top: 40rpx;
	}

	.tip {
		font-size: 24rpx;
		color: #888888;
		line-height: 40rpx;
		margin: 16rpx 0;
	}

	.row {
		display: flex;
		align-items: center;
		justify-content: space-between;
		height: 100rpx;
		border-bottom: 1rpx solid #eeeeee;
		font-size: 30rpx;
	}

	.label {
		color: #333333;
	}

	.value-wrap {
		text-align: right;
	}

	.value {
		color: #000000;
		font-weight: bold;
		padding: 0 10rpx;
	}

	.btn-single {
		display: flex;
		align-items: center;
		justify-content: center;
		box-sizing: border-box;
		margin-top: 30rpx;
		margin-bottom: 30rpx;
		padding: 0;
		background-color: #000000;
		color: #ffffff;
		width: 100%;
		height: 80rpx;
		line-height: 80rpx;
		font-size: 28rpx;
		border: none;
	}

	.btn-single::after {
		border: none;
	}

	.btn-group {
		display: flex;
		justify-content: space-between;
		margin-top: 60rpx;
	}

	.btn {
		display: flex;
		align-items: center;
		justify-content: center;
		box-sizing: border-box;
		flex: 1;
		margin: 0 10rpx;
		padding: 0;
		background-color: #000000;
		height: 80rpx;
		line-height: 80rpx;
		text-align: center;
		font-size: 28rpx;
		color: #ffffff;
		border: none;
	}

	.btn::after {
		border: none;
	}

	.result-box {
		margin-top: 20rpx;
	}

	.result-item {
		border: 1rpx solid #eeeeee;
		border-radius: 8rpx;
		padding: 20rpx;
		margin-top: 20rpx;
	}

	.result-line {
		font-size: 26rpx;
		color: #333333;
		line-height: 44rpx;
	}
</style>
