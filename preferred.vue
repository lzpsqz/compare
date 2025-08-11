<template>
	<view class="template-hot tn-safe-area-inset-bottom" v-show="configInfo.xcx_sh==2">
		<view class="group-wrap tn-bg-white" id="page_tips" style="margin-top: 150rpx;">
			<mescroll-body ref="mescrollRef" @down="downCallback" @up="upCallback">
				<view>
					<view>
						<view class="tn-margin-bottom-lg">
							<block v-for="(item, indexhuodong) in content" :key="indexhuodong">
								<view class="article-shadow tn-margin"
									@click="tn('/circlePages/blogger_other?id='+item.id+'&groupid='+groupid+'&list='+JSON.stringify(content.map( item=>  item.id ) ) )">
									<view class="tn-flex">
                    <!-- 头像 -->
										<view class="image-pic tn-margin-sm tn-flex tn-flex-col-center">
											<tn-avatar size="lg" shape="square" :src="item.avatar"></tn-avatar>
										</view>
										<view class="tn-margin-xs tn-padding-top-xs" style="width: 100%;">
                      <!-- 用户信息列表姓名 -->
											<view class="tn-text-lg tn-text-bold clamp-text-1 tn-text-justify">
												{{item.nickname}}
											</view>
                      <!-- v-if判断男女 -->
											<view class="tn-flex tn-flex-row-between tn-flex-col-between tn-padding-top-xs">
												<view v-if="item.sex ==1">
													<view class="justify-content-item tn-flex tn-flex-col-center" style="width: 250rpx;">
														性别:男
													</view>
												</view>
												<view v-else>
													<view class="justify-content-item tn-flex tn-flex-col-center" style="width: 250rpx;">
														性别:女
													</view>
												</view>
											</view>
                      <!-- 年龄 -->
											<view class="tn-text-lg clamp-text-1 tn-text-justify">
												年龄： {{item.age}}
											</view>
                      <!-- 身高隐藏了 -->
											<view class="tn-text-lg clamp-text-1 tn-text-justify"
												style="display: none;">
												身高：{{item.shengao || '未知' }}
											</view>
											<view class="tn-text-lg clamp-text-1 tn-text-justify"
												style="display: none;">
												体重：{{item.tizhong || '未知'}}
											</view>
                      <!-- 地区 -->
											<view class="tn-flex tn-flex-row-between tn-flex-col-between">
												<view
													class="justify-content-item tn-color-gray tn-text-center tn-color-gray"
													style="padding-top: 5rpx;">
													<text class="tn-padding-right tn-text-df">
														地区： {{item.city}}
													</text>
												</view>
											</view>
										</view>
									</view>
								</view>
							</block>
						</view>
					</view>
				</view>
			</mescroll-body>
		</view>
	</view>
</template>


<script>
	import template_page_mixin from '@/libs/mixin/template_page_mixin.js';
	import MescrollBody from '@/components/mescroll-uni/mescroll-body.vue';
	import MescrollUni from '@/components/mescroll-uni/mescroll-uni.vue';
	import MescrollMixin from '@/components/mescroll-uni/mescroll-mixins.js';
	import { mapState } from 'vuex';
	export default {
		computed: {
			...mapState({
				configInfo: (state) => {
					if (state.configInfo.xcx_sh == 1) {
						uni.hideTabBar()
					}
					return state.configInfo 
				}
			}),
		},
		name: 'TemplateGroup',
		mixins: [template_page_mixin, MescrollMixin],
		components: {
			MescrollBody
		},
		data() {
			return {
				longtouching: false,
				daojushow: false,
				title: '',
				groupid: 0,
				daojuid: 0,
				daojulist: [],
				searchKey: '',
				laheianniu: '',
				lahei: '',
				loginBoxFlag: false,
				show_fabu: false,
				cardCur: 0,
				content: [],
				userInfo: {},
				userlist: [],
				tokenlogin: '',
				qiehuanStatus: true,
			}
		},

		onPullDownRefresh() {
			console.log(444);
			this.qiehuanStatus = false;
			this.mescroll.resetUpScroll();
			setTimeout(function() {
				uni.stopPullDownRefresh();
			}, 1000);
		},
		mounted() {
			let that = this
			this.tokenlogin = uni.getStorageSync('token')

			uni.$off('setLoginBoxFlag_preferred');
			uni.$on('setLoginBoxFlag_preferred', loginBoxFlag => {
				that.loginBoxFlag = loginBoxFlag;
			});

			uni.$on('loginok', data => {
				that.tokenlogin = uni.getStorageSync('token')
				that.mescroll.resetUpScroll()
			});

			this.mescroll.optDown.use = false
			uni.$on('indexpreferred', data => {
				if (!uni.getStorageSync('token')) {
					that.loginBoxFlag = true
					return false;
				} else {
					//that.show_fabu = true
				}
			});
			that.content = uni.getStorageSync('chatlist')
			// 注册接受消息监听
			uni.$on('listMessage', (message) => {
				if (message.type == 'text' || message.type == 'mp3' || message.type == 'image') {
					setTimeout(() => {
						that.mescroll.resetUpScroll();
					}, 2000);
				}
			});
			this.setPermissions()
		},
		onLoad(option) {
			console.log(new Date().getTime() / 1000)
			if (option.title) {
				this.title = option.title;
			}
			if (option.groupid) {
				this.groupid = option.groupid;
			}
			if (!uni.getStorageSync('token')) {
				uni.switchTab({
					url: '/pages/mine/mine' // 目标 tabbar 页面路径
				});
			}
			this.getUserInfo();
			this.upCallback({
				num: 1
			})
		},
		onShow() {
		},

		methods: {
			sousuo() {
				uni.navigateTo({
					url: '/homePages/search'
				})
			},
			jubao() {
				uni.navigateTo({
					url: '/minePages/jubao'
				})
			},
			/**
			 * 点击聊天
			 * @param {Object} item
			 * @param {Object} index
			 */
			jinru(item, index) {
				let that = this;
				let time = new Date().getTime();
				that.$request({
					loading: 1,
					method: 'post',
					url: '/api/chat/get_user_info',
					data: {
						toid: item.id
					},
				}).then((result) => {
					if (result.data.code == 200) {
						// 状态1聊天2分享3vip
						let status = result.data.data
						if (status == 1) {
							this.navigateToFn({
								url: '/minePages/chat/talk?toid=' + item.id + '&toname=' + item.username +
									'&title=' + that.title,
								checkLogin: true
							})
						} else if (status == 2) {
							uni.showModal({
								title: '提示',
								content: '分享好友后可继续畅聊',
								confirmText: '确定',
								showCancel: false,
								success: function(res) {
									if (res.confirm) {
										uni.share({
											provider: "weixin",
											scene: "WXSceneSession",
											type: 0,
											href: "/pages/login/login?daren_id=" + uni
												.getStorageSync('daren_id'),
											title: "芭秋",
											summary: "我正在使用芭秋，赶紧跟我一起来体验吧！",
											imageUrl: "https://jyxcx.php.ski/uploads/1/file/20241022/5fa88daa3895ba9284affd1fd5db54f2.jpg",
											success: function(res) {
												console.log("success:" + JSON.stringify(
													res));
											},
											fail: function(err) {
												console.log("fail:" + JSON.stringify(err));
											}
										});
									} else if (res.cancel) {
										console.log('用户点击取消');
									}
								}
							});
						} else {
							uni.showModal({
								title: '提示',
								content: '请前往开通vip',
								confirmText: '前往开通',
								showCancel: false,
								success: function(res) {
									if (res.confirm) {
										uni.redirectTo({
											url: '/minePages/vip',
											openType: 'redirect'
										})
									} else if (res.cancel) {
										console.log('用户点击取消');
									}
								}
							});
						}
					}
				})
			},
			async getUserInfo() {
				let that = this;
				let result = await that.$request({
					loading: 1,
					method: 'post',
					url: '/api/chat/get_user_info',
					data: {}
				});
				if (result.data.code == 200) {
					that.userInfo = result.data.data
				}
			},
			denglu() {
				this.loginBoxFlag = true
			},

			refreshFn() {
				console.log('登录返回')
				this.mescroll.resetUpScroll();
			},

			qiehuan(type, title) {
				this.navigateToFn({
					url: '/minePages/my_msg?type=' + type + '&title=' + title,
					checkLogin: true
				})
			},
			/// 列表调用
			downCallback(mescroll) {
				mescroll.endSuccess();
				mescroll.resetUpScroll();
			},
			async upCallback(mescroll) {
				let that = this;
				if (!uni.getStorageSync('token')) {
					that.mescroll.endErr()
					return
				}
				let result = await that.$request({
					loading: 0,
					method: 'post',
					url: '/api/chat/get_user_list',
					data: {
						id: that.id,
						page: mescroll.num
					}
				});
				if (result.statusCode == 200) {
					if (result.data.code == 200) {
						if (mescroll.num == 1) {
							that.content = result.data.data.data;
							if (result.data.data.data.length == 0) {
								that.mescroll.endErr()
								return
							}
						} else {
							that.content = that.content.concat(result.data.data.data);
						}
						that.mescroll.endSuccess(result.data.data.data.length, result.data.data.data
							.length >= mescroll
							.size);
						uni.setStorageSync('chatlist', that.content)
					} else {
						uni.showToast({
							icon: 'none',
							title: result.data.msg
						});
					}
				} else {
					uni.showToast({
						icon: 'none',
						title: that.$errorMsg
					});
				}
			},
			// cardSwiper
			cardSwiper(e) {
				this.cardCur = e.detail.current
			},
			// 跳转
			tn(e) {
				uni.navigateTo({
					url: e,
				});
			},


			setPermissions() {
				// #ifdef APP-PLUS
				if (plus.os.name == 'Android') { // 判断是Android
					var main = plus.android.runtimeMainActivity();
					var pkName = main.getPackageName();
					var uid = main.getApplicationInfo().plusGetAttribute("uid");
					var NotificationManagerCompat = plus.android.importClass(
						"android.support.v4.app.NotificationManagerCompat");
					//android.support.v4升级为androidx
					if (NotificationManagerCompat == null) {
						NotificationManagerCompat = plus.android.importClass(
							"androidx.core.app.NotificationManagerCompat");
					}
					var areNotificationsEnabled = NotificationManagerCompat.from(main)
						.areNotificationsEnabled();
					// 未开通‘允许通知’权限，则弹窗提醒开通，并点击确认后，跳转到系统设置页面进行设置
					if (!areNotificationsEnabled) {
						uni.showModal({
							title: '通知权限开启提醒',
							content: '您还没有开启通知权限，无法接受到消息通知，请前往设置！',
							showCancel: true,
              cancelText: '取消',
							confirmText: '去设置',
							success: function(res) {
								if (res.confirm) {
									var Intent = plus.android.importClass(
										'android.content.Intent');
									var Build = plus.android.importClass("android.os.Build");
									//android 8.0引导
									if (Build.VERSION.SDK_INT >= 26) {
										var intent = new Intent(
											'android.settings.APP_NOTIFICATION_SETTINGS');
										intent.putExtra('android.provider.extra.APP_PACKAGE',
											pkName);
									} else if (Build.VERSION.SDK_INT >= 21) { //android 5.0-7.0
										var intent = new Intent(
											'android.settings.APP_NOTIFICATION_SETTINGS');
										intent.putExtra("app_package", pkName);
										intent.putExtra("app_uid", uid);
									} else { //(<21)其他--跳转到该应用管理的详情页
										intent.setAction(Settings
											.ACTION_APPLICATION_DETAILS_SETTINGS);
										var uri = Uri.fromParts("package", mainActivity
											.getPackageName(),
											null);
										intent.setData(uri);
									}
									// 跳转到该应用的系统通知设置页
									main.startActivity(intent);
								}
							}
						});
					}
				} else if (plus.os.name == 'iOS') { // 判断是ISO
					var isOn = undefined;
					var types = 0;
					var app = plus.ios.invoke('UIApplication', 'sharedApplication');
					var settings = plus.ios.invoke(app, 'currentUserNotificationSettings');
					if (settings) {
						types = settings.plusGetAttribute('types');
						plus.ios.deleteObject(settings);
					} else {
						types = plus.ios.invoke(app, 'enabledRemoteNotificationTypes');
					}
					plus.ios.deleteObject(app);
					isOn = (0 != types);
					if (isOn == false) {
						uni.showModal({
							title: '通知权限开启提醒',
							content: '您还没有开启通知权限，无法接受到消息通知，请前往设置！',
							showCancel: true,
              cancelText: '取消',
							confirmText: '去设置',
							success: function(res) {
								if (res.confirm) {
									var app = plus.ios.invoke('UIApplication',
										'sharedApplication');
									var setting = plus.ios.invoke('NSURL', 'URLWithString:',
										'app-settings:');
									plus.ios.invoke(app, 'openURL:', setting);
									plus.ios.deleteObject(setting);
									plus.ios.deleteObject(app);
								}
							}
						});
					}
				}
				// #endif

			}

		},
  }
</script>
<style lang="scss" scoped>
	/* 胶囊*/
	.tn-custom-nav-bar__back {
		width: 100%;
		height: 100%;
		position: relative;
		display: flex;
		justify-content: space-evenly;
		align-items: center;
		box-sizing: border-box;
		background-color: rgba(0, 0, 0, 0.03);
		border-radius: 1000rpx;
		border: 1rpx solid rgba(255, 255, 255, 0.5);
		// color: #FFFFFF;
		font-size: 18px;

		.icon {
			display: block;
			flex: 1;
			margin: auto;
			text-align: center;
		}

		&:before {
			content: " ";
			width: 1rpx;
			height: 110%;
			position: absolute;
			top: 22.5%;
			left: 0;
			right: 0;
			margin: auto;
			transform: scale(0.5);
			transform-origin: 0 0;
			pointer-events: none;
			box-sizing: border-box;
			opacity: 0.05;
			background-color: #000000;
		}
	}


	/* 轮播视觉差 start */
	.card-swiper {
		height: 500rpx !important;
	}

	.card-swiper swiper-item {
		width: 750rpx !important;
		left: 0rpx;
		box-sizing: border-box;
		// padding: 0rpx 30rpx 90rpx 30rpx;
		overflow: initial;
	}

	.card-swiper swiper-item .swiper-item {
		width: 100%;
		display: block;
		height: 100%;
		transform: scale(1);
		transition: all 0.2s ease-in 0s;
		overflow: hidden;
	}

	.card-swiper swiper-item.cur .swiper-item {
		transform: none;
		transition: all 0.2s ease-in 0s;
	}

	.image-banner {
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.image-banner image {
		width: 100%;
		height: 100%;
	}

	/* 轮播指示点 start*/
	.indication {
		z-index: 9999;
		width: 100%;
		height: 36rpx;
		position: absolute;
		display: flex;
		flex-direction: row;
		align-items: center;
		justify-content: center;
		opacity: 0;
	}

	.spot {
		background-color: #FFFFFF;
		opacity: 0.6;
		width: 10rpx;
		height: 10rpx;
		border-radius: 20rpx;
		top: -60rpx;
		margin: 0 8rpx !important;
		position: relative;
	}

	.spot.active {
		opacity: 1;
		width: 30rpx;
		background-color: #FFFFFF;
	}

	/* 顶部店铺 */
	.shop-function {
		position: relative;
		z-index: 1;
		margin-top: -450rpx;
		padding-bottom: 110rpx;
		background-image: linear-gradient(rgba(255, 255, 255, 0.01), rgba(0, 0, 0, 0.4));
	}

	/* 阴影 start*/
	.group-shadow {
		border-radius: 15rpx;
		box-shadow: 0rpx 0rpx 50rpx 0rpx rgba(0, 0, 0, 0.07);
	}

	/* 头像 start */
	.logo-image {
		width: 110rpx;
		height: 110rpx;
		position: relative;
	}

	.logo-pic {
		background-size: cover;
		background-repeat: no-repeat;
		// background-attachment:fixed;
		background-position: top;
		box-shadow: 0rpx 0rpx 80rpx 0rpx rgba(0, 0, 0, 0.15);
		border-radius: 10px;
		overflow: hidden;
		// background-color: #FFFFFF;
	}

	/* 内容*/
	.group-wrap {
		position: relative;
		z-index: 1;
		// padding: 20rpx 30rpx;
		margin-top: -130rpx;
		margin-bottom: 40rpx;
		border-radius: 30rpx 30rpx 0 0;
	}

	/* 文章内容 start*/
	.blogger {
		&__item {
			padding: 30rpx;
		}

		&__author {
			&__btn {
				margin-right: -12rpx;
				opacity: 0.5;
			}
		}

		&__desc {
			line-height: 55rpx;

			&__label {
				padding: 0 20rpx;
				margin: 0rpx 18rpx 0 0;

				&--prefix {
					color: #00FFC8;
					padding-right: 10rpx;
				}
			}

			&__content {}
		}

		&__content {
			margin-top: 18rpx;
			padding-right: 18rpx;

			&__data {
				line-height: 46rpx;
				text-align: justify;
				overflow: hidden;
				transition: all 0.25s ease-in-out;

			}

			&__status {
				margin-top: 10rpx;
				font-size: 26rpx;
				color: #82B2FF;
			}
		}

		&__main-image {
			border-radius: 16rpx;

			&--1 {
				max-width: 80%;
				max-height: 300rpx;
			}

			&--2 {
				max-width: 260rpx;
				max-height: 260rpx;
			}

			&--3 {
				height: 212rpx;
				width: 100%;
			}
		}

		&__count-icon {
			font-size: 40rpx;
			padding-right: 5rpx;
		}

		&__ad {
			width: 100%;
			height: 500rpx;
			transform: translate3d(0px, 0px, 0px) !important;

			::v-deep .uni-swiper-slide-frame {
				transform: translate3d(0px, 0px, 0px) !important;
			}

			.uni-swiper-slide-frame {
				transform: translate3d(0px, 0px, 0px) !important;
			}

			&__item {
				position: absolute;
				width: 100%;
				height: 100%;
				transform-origin: left center;
				transform: translate3d(100%, 0px, 0px) scale(1) !important;
				transition: transform 0.25s ease-in-out;
				z-index: 1;

				&--0 {
					transform: translate3d(0%, 0px, 0px) scale(1) !important;
					z-index: 4;
				}

				&--1 {
					transform: translate3d(13%, 0px, 0px) scale(0.9) !important;
					z-index: 3;
				}

				&--2 {
					transform: translate3d(26%, 0px, 0px) scale(0.8) !important;
					z-index: 2;
				}
			}

			&__content {
				border-radius: 40rpx;
				width: 640rpx;
				height: 500rpx;
				overflow: hidden;
			}

			&__image {
				width: 100%;
				height: 100%;
			}
		}
	}

	/* 文章内容 end*/

	/* 间隔线 start*/
	.tn-strip-bottom {
		width: 100%;
		border-bottom: 20rpx solid rgba(241, 241, 241, 0.8);
	}


	/* 间隔线 end*/


	/* 悬浮 */
	.tnxuanfu {
		animation: suspension 3s ease-in-out infinite;
	}

	@keyframes suspension {

		0%,
		100% {
			transform: translateY(0);
		}

		50% {
			transform: translateY(-0.8rem);
		}
	}

	/* 悬浮按钮 */
	.button-shop {
		width: 90rpx;
		height: 90rpx;
		display: flex;
		flex-direction: row;
		position: fixed;
		left: 5rpx;
		top: 5rpx;
		z-index: 1001;
		border-radius: 100px;
		opacity: 0.9;
	}


	/* 按钮 */
	.edit {
		bottom: 300rpx;
		right: 125rpx;
		position: fixed;
		z-index: 9999;
	}


	.bg1 {
		margin-top: 8px;
		font-size: 30px;
		color: #ffffff;
		width: 100%;
		height: 100%;
	}

	.tn-fab {
		&__box {
			display: flex;
			justify-content: center;
			align-items: flex-start;
			flex-direction: column;
			position: fixed;
			transition: all 0.25s ease-in-out;
		}

		&--right {
			align-items: flex-end;
		}

		&__btns {
			transition: all 0.25s cubic-bezier(0, .13, 0, 1.43);
			transform-origin: 80% bottom;

			&__animation--up {
				opacity: 0;
				transform: translateY(100%);
			}

			&__animation--around {
				position: absolute;
				top: 0;
				left: 0;
			}

			&--visible--up {
				// visibility: visible;
				opacity: 1;
				transform: translateY(0);
			}

			&--visible--around {
				// visibility: visible;
				// opacity: 1;
			}
		}

		&__item {
			display: flex;
			justify-content: flex-end;
			align-items: center;
			padding-bottom: 20rpx;

			&__animation--around {
				position: absolute;
				top: 0;
				left: 0;
				transition: transform 0.25s ease-in-out;
				transform-origin: 50% 50%;
				padding-bottom: 0 !important;
			}

			&--left {
				flex-flow: row-reverse;
			}

			&__text {
				&--left {
					padding-left: 14rpx;
				}

				&--right {
					padding-right: 14rpx;
				}
			}

			&__btn {
				display: flex;
				align-items: center;
				justify-content: center;
				box-shadow: 0 0 5rpx 2rpx rgba(0, 0, 0, 0.07);
				transition: all 0.2s linear;

				&--active {
					animation-name: fab-button-animation;
					animation-duration: 0.2s;
					animation-timing-function: cubic-bezier(0, .13, 0, 1.43);
				}

				&__title {
					width: 90%;
					text-align: center;
					white-space: nowrap;
					overflow: hidden;
					text-overflow: ellipsis;
				}

				&__icon {
					text-align: center;
					font-size: 64rpx;
				}

				&__image {
					display: block;
				}
			}
		}

		&__mask {
			position: fixed;
			top: 0;
			left: 0;
			right: 0;
			bottom: 0;
			background-color: $tn-mask-bg-color;
			transition: all 0.2s ease-in-out;
			opacity: 0;

			&--visible {
				opacity: 1;
			}
		}
	}

	@keyframes fab-button-animation {
		0% {
			transform: scale(0.6);
		}

		// 20% {
		//   transform: scale(1.8);
		// }
		// 40% {
		//   transform: scale(0.4);
		// }
		// 50% {
		//   transform: scale(1.4);
		// }
		// 80% {
		//   transform: scale(0.8);
		// }
		100% {
			transform: scale(1);
		}
	}


	// 新增活动

	/* 资讯主图 start*/
	.image-article {
		border-radius: 8rpx;
		// border: 1rpx solid #F8F7F8;
		width: 200rpx;
		height: 200rpx;
		position: relative;
	}

	.image-pic {
		background-size: cover;
		background-repeat: no-repeat;
		// background-attachment:fixed;
		background-position: top;
		border-radius: 10rpx;
	}

	.article-shadow {
		border-radius: 15rpx;
		box-shadow: 0rpx 0rpx 50rpx 0rpx rgba(0, 0, 0, 0.07);
	}

	/* 文字截取*/
	.clamp-text-1 {
		-webkit-line-clamp: 1;
		display: -webkit-box;
		-webkit-box-orient: vertical;
		text-overflow: ellipsis;
		overflow: hidden;
	}

	.clamp-text-2 {
		-webkit-line-clamp: 2;
		display: -webkit-box;
		-webkit-box-orient: vertical;
		text-overflow: ellipsis;
		overflow: hidden;
	}

	/* 标签内容 start*/
	.tn-tag-content {
		&__item {
			display: inline-block;
			line-height: 35rpx;
			padding: 5rpx 25rpx;

			&--prefix {
				padding-right: 10rpx;
			}
		}
	}

	// end
</style>