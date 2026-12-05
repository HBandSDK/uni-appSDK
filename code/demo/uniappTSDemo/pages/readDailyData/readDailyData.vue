<template>
	<view class="box">
		<view class="box-day">
			<view class="day-item" @click="readData(0)">今天</view>
			<view class="day-item" @click="readData(1)">昨天</view>
			<view class="day-item" @click="readData(2)">前天</view>
		</view>
		<view class="box-data">
			<view>读取进度：{{device.Progress}}</view>
			<view>
				<view class="data-item" v-for="item in device.content" :key="item.date">
					<text>时间：{{item.date}}</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	// 引入方式一:
	// // 整体引入
	// import sdk from '../../common/index.js'

	// // // 然后自己解构出来
	// const {
	// 	veepooBle,
	// 	veepooFeature
	// } = sdk;

	// 引入方式二：
	import {
		veepooBle,
		veepooFeature
	} from '../../common/index.js'
	// 功能汇总第二包已在连接/初始化时按包缓存，key 为 featureSummary2
	const FEATURES2_STORAGE_KEY = 'featureSummary2'

	// HRVType 命中这些值时，rr50 取全天；否则只取前 7 小时
	const FULL_DAY_HRV_TYPES = [3]

	// 是否强制全天：需要临时忽略 HRVType 时改为 true
	const FORCE_FULL_DAY = false

	function getHrvType() {
		let features2 = uni.getStorageSync(FEATURES2_STORAGE_KEY)
		if (!features2) return -1
		// App 端存储可能以字符串形式返回，做一次兼容
		if (typeof features2 === 'string') {
			try {
				features2 = JSON.parse(features2)
			} catch (err) {
				return -1
			}
		}
		const value = Number(features2.HRVType)
		return isFinite(value) ? value : -1
	}
	export default {
		data() {
			return {
				device: {}
			}
		},
		onShow() {
			this.notifyMonitorValueChange()
		},
		methods: {
			onLoad() {
				let data = {
					status: true
				}
				veepooBle.veepooUniAppSDKRawDataShowStatus(data)
			},


			readData(e) {
				let self = this;
				let index = e
				let data = {
					day: index, // 0 今天  1 昨天 2 前天
					package: 0
				}


				veepooFeature.veepooSendReadDailyDataManager(data);
				console.log('实现了读取日常的数据接口')

			},

			notifyMonitorValueChange() {
				let self = this;
				veepooBle.veepooUniAppSDKNotifyMonitorValueChange(function(e) {
					console.log("日常数据 监听蓝牙回调=>", e);
					// 睡眠数据
					if (e && e.type == 5) {
						self.$set(self, 'device', e);
						if (e && e.type == 5 && e.Progress == 100) {
							console.log("日常数据====》", e.content.reverse())
							let content = e.content.reverse();
							let arr = []
							let rr50Array = [];

							// 根据功能汇总第二包的 HRVType 决定 rr50 取全天还是前 7 小时
							const hrvType = getHrvType();
							const fullDay = FORCE_FULL_DAY || FULL_DAY_HRV_TYPES.indexOf(hrvType) > -1;
							console.log('功能汇总 HRVType=' + hrvType + '，rr50 取' + (fullDay ? '全天' : '前 7 小时'));

							content.forEach((item) => {
								let obj = item.bloodPressure
								let date = item.date.split("-");
								// 获取7小时rr50值
								if (fullDay || Number(date[3]) < 7) {
									// console.log("item.rr50=>", item.rr50)
									rr50Array.push(...item.rr50)
								}
								arr.push(obj)
							});
							console.log('rr50Array==>', rr50Array);
							console.log('rr50Array.length==>', rr50Array.length);

							let drawArr = veepooFeature.veepooGetLorentzScatterPlotData(rr50Array);
							console.log("洛伦兹散点图==>", drawArr)
							let starIndexs = veepooFeature.veepooGetLorentzScatterPlotStarIndex(rr50Array);
							console.log("洛伦兹星级starIndexs==>", starIndexs);
							console.log("arr=>", arr)
							let similarity = veepooFeature.VeepooGetLorentzScatterPlotSimilarity(rr50Array);
							console.log("洛伦兹相似度similarity=>", similarity)
						}
					}
				})
			},
		}
	}
</script>

<style>
	.box-day {
		font-size: 14px;
		margin: 30rpx auto;
		text-align: center;
		display: flex;
		justify-content: space-around;

	}

	.day-item {
		width: 25%;
		height: 70rpx;
		line-height: 70rpx;
		color: white;
		border-radius: 15rpx;
		background-color: #a8a8a8;
	}

	.box-data {
		padding: 15rpx 30rpx;
	}

	.data-item {
		line-height: 30px;
	}
</style>