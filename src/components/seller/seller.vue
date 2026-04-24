<template>
  <div class="seller" ref="seller">
    <div class="seller-content">
      <div class="overview">
        <h1 class="title">{{seller.name}}</h1>
        <div class="desc border-1px">
          <star :size="36" :score="seller.score"></star>
          <span class="text">({{seller.ratingCount}})</span>
          <span class="text">月售{{seller.sellCount}}单</span>
        </div>
        <ul class="remark">
          <li class="block">
            <h2>起送价</h2>
            <div class="content">
              <span class="stress">{{seller.minPrice}}</span>元
            </div>
          </li>
          <li class="block">
            <h2>商家配送</h2>
            <div class="content">
              <span class="stress">{{seller.deliveryPrice}}</span>元
            </div>
          </li>
          <li class="block">
            <h2>平均配送时间</h2>
            <div class="content">
              <span class="stress">{{seller.deliveryTime}}</span>分钟
            </div>
          </li>
        </ul>
        <div class="favorite" @click="toggleFavorite">
          <span class="icon-favorite" :class="{'active':favorite}"></span>
          <span class="text">{{favoriteText}}</span>
        </div>
      </div>
      <split></split>
      <div class="bulletin">
        <h1 class="title">公告与活动</h1>
        <div class="content-wrapper border-1px">
          <p class="content">{{seller.bulletin}}</p>
        </div>
        <ul v-if="seller.supports" class="supports">
          <li class="support-item border-1px" v-for="(item,index) in seller.supports">
            <span class="icon" :class="classMap[seller.supports[index].type]"></span>
            <span class="text">{{seller.supports[index].description}}</span>
          </li>
        </ul>
      </div>
      <split></split>
      <div class="pics">
        <h1 class="title">商家实景</h1>
        <div class="pic-wrapper" ref="picWrapper">
          <ul class="pic-list" ref="picList">
            <li class="pic-item" v-for="pic in seller.pics">
              <img :src="pic" width="120" height="90">
            </li>
          </ul>
        </div>
      </div>
      <split></split>
      <div class="info">
        <h1 class="title border-1px">商家信息</h1>
        <ul>
          <li class="info-item" v-for="info in seller.infos">{{info}}</li>
        </ul>
      </div>
    </div>
    <div class="chat-float-btn" @click="toggleChatPanel">
      <i class="icon-message"></i>
      <span class="chat-badge" v-show="unreadCount > 0">{{unreadCount}}</span>
    </div>
    <transition name="slide-right">
      <div class="chat-panel" v-show="showChatPanel">
        <div class="chat-header">
          <span class="back-btn" @click="toggleChatPanel">
            <i class="icon-arrow_lift"></i>
          </span>
          <span class="chat-title">商家客服</span>
        </div>
        <div class="chat-content" ref="chatContent">
          <div class="chat-messages">
            <div class="message-item" :class="{'self': msg.isSelf}" v-for="(msg, index) in chatMessages" :key="index">
              <div class="avatar" v-if="!msg.isSelf">
                <img :src="seller.avatar" alt="">
              </div>
              <div class="message-content">
                <div class="bubble">
                  {{msg.text}}
                </div>
                <div class="time">
                  {{msg.time}}
                </div>
              </div>
              <div class="avatar" v-if="msg.isSelf">
                <img src="http://static.galileo.xiaojukeji.com/static/tms/default_header.png" alt="">
              </div>
            </div>
          </div>
        </div>
        <div class="chat-footer">
          <div class="input-wrapper">
            <input type="text" v-model="chatInput" placeholder="输入您的问题..." @keyup.enter="sendMessage">
          </div>
          <div class="send-btn" @click="sendMessage">
            发送
          </div>
        </div>
      </div>
    </transition>
    <transition name="fade">
      <div class="chat-mask" v-show="showChatPanel" @click="toggleChatPanel"></div>
    </transition>
  </div>
</template>

<script>
  import BScroll from 'better-scroll';
  import {saveToLocal, loadFromLocal} from 'common/js/store';
  import star from 'components/star/star';
  import split from 'components/split/split';

  export default {
    props: {
      seller: {
        type: Object
      }
    },
    data() {
      return {
        favorite: (() => {
          return loadFromLocal(this.seller.id, 'favorite', false);
        })(),
        showChatPanel: false,
        chatInput: '',
        chatMessages: [
          {
            text: '您好，欢迎光临！有什么可以帮助您的吗？',
            time: '10:00',
            isSelf: false
          }
        ],
        unreadCount: 1
      };
    },
    computed: {
      favoriteText() {
        return this.favorite ? '已收藏' : '收藏';
      }
    },
    created() {
      this.classMap = ['decrease', 'discount', 'special', 'invoice', 'guarantee'];
    },
    watch: {
      'seller'() {
        this.$nextTick(() => {
          this._initScroll();
          this._initPics();
        });
      }
    },
    mounted() {
      this.$nextTick(() => {
        this._initScroll();
        this._initPics();
      });
    },
    methods: {
      toggleFavorite(event) {
        if (!event._constructed) {
          return;
        }
        this.favorite = !this.favorite;
        saveToLocal(this.seller.id, 'favorite', this.favorite);
      },
      _initScroll() {
        if (!this.scroll) {
          this.scroll = new BScroll(this.$refs.seller, {
            click: true
          });
        } else {
          this.scroll.refresh();
        }
      },
      _initPics() {
        if (this.seller.pics) {
          let picWidth = 120;
          let margin = 6;
          let width = (picWidth + margin) * this.seller.pics.length - margin;
          this.$refs.picList.style.width = width + 'px';
          this.$nextTick(() => {
            if (!this.picScroll) {
              this.picScroll = new BScroll(this.$refs.picWrapper, {
                scrollX: true,
                eventPassthrough: 'vertical'
              });
            } else {
              this.picScroll.refresh();
            }
          });
        }
      },
      toggleChatPanel() {
        this.showChatPanel = !this.showChatPanel;
        if (this.showChatPanel) {
          this.unreadCount = 0;
          this.$nextTick(() => {
            this._initChatScroll();
          });
        }
      },
      _initChatScroll() {
        if (this.$refs.chatContent) {
          if (!this.chatScroll) {
            this.chatScroll = new BScroll(this.$refs.chatContent, {
              click: true
            });
          } else {
            this.chatScroll.refresh();
          }
          this.chatScroll.scrollTo(0, this.chatScroll.maxScrollY, 300);
        }
      },
      sendMessage() {
        if (!this.chatInput.trim()) {
          return;
        }

        const now = new Date();
        const time = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString().padStart(2, '0');

        this.chatMessages.push({
          text: this.chatInput.trim(),
          time: time,
          isSelf: true
        });

        const inputText = this.chatInput.trim();
        this.chatInput = '';

        this.$nextTick(() => {
          this._initChatScroll();
        });

        setTimeout(() => {
          const replies = [
            '感谢您的咨询！我们会尽快为您处理。',
            '您的问题我们已经收到，稍后会有专人回复您。',
            '您好，请问还有其他问题吗？',
            '非常感谢您的反馈，我们会不断改进服务质量。',
            '您的问题很重要，我们会认真对待并及时解决。'
          ];
          const randomReply = replies[Math.floor(Math.random() * replies.length)];
          const replyTime = new Date();
          const replyTimeStr = replyTime.getHours().toString().padStart(2, '0') + ':' + replyTime.getMinutes().toString().padStart(2, '0');

          this.chatMessages.push({
            text: randomReply,
            time: replyTimeStr,
            isSelf: false
          });

          this.$nextTick(() => {
            this._initChatScroll();
          });
        }, 1000);
      }
    },
    components: {
      star,
      split
    }
  };
</script>

<style lang="stylus" rel="stylesheet/stylus">
  @import "../../common/stylus/mixin.styl"

  .seller
    position: absolute
    top: 174px
    bottom: 0
    left: 0
    width: 100%
    overflow: hidden
    .overview
      position: relative
      padding: 18px
      .title
        margin-bottom: 8px
        line-height: 14px
        color: rgb(7, 17, 27)
        font-size: 14px
      .desc
        padding-bottom: 18px
        border-1px(rgba(7, 17, 27, 0.1))
        font-size: 0
        .star
          display: inline-block
          margin-right: 8px
          vertical-align: top
        .text
          display: inline-block
          margin-right: 12px
          line-height: 18px
          vertical-align: top
          font-size: 10px
          color: rgb(77, 85, 93)
      .remark
        display: flex
        padding-top: 18px
        .block
          flex: 1
          text-align: center
          border-right: 1px solid rgba(7, 17, 27, 0.1)
          &:last-child
            border: none
          h2
            margin-bottom: 4px
            line-height: 10px
            font-size: 10px
            color: rgb(147, 153, 159)
          .content
            line-height: 24px
            font-size: 10px
            color: rgb(7, 17, 27)
            .stress
              font-size: 24px
      .favorite
        position: absolute
        width: 50px
        right: 11px
        top: 18px
        text-align: center
        .icon-favorite
          display: block
          margin-bottom: 4px
          line-height: 24px
          font-size: 24px
          color: #d4d6d9
          &.active
            color: rgb(240, 20, 20)
        .text
          line-height: 10px
          font-size: 10px
          color: rgb(77, 85, 93)
    .bulletin
      padding: 18px 18px 0 18px
      .title
        margin-bottom: 8px
        line-height: 14px
        color: rgb(7, 17, 27)
        font-size: 14px
      .content-wrapper
        padding: 0 12px 16px 12px
        border-1px(rgba(7, 17, 27, 0.1))
        .content
          line-height: 24px
          font-size: 12px
          color: rgb(240, 20, 20)
      .supports
        .support-item
          padding: 16px 12px
          border-1px(rgba(7, 17, 27, 0.1))
          font-size: 0
          &:last-child
            border-none()
        .icon
          display: inline-block
          width: 16px
          height: 16px
          vertical-align: top
          margin-right: 6px
          background-size: 16px 16px
          background-repeat: no-repeat
          &.decrease
            bg-image('decrease_4')
          &.discount
            bg-image('discount_4')
          &.guarantee
            bg-image('guarantee_4')
          &.invoice
            bg-image('invoice_4')
          &.special
            bg-image('special_4')
        .text
          line-height: 16px
          font-size: 12px
          color: rgb(7, 17, 27)
    .pics
      padding: 18px
      .title
        margin-bottom: 12px
        line-height: 14px
        color: rgb(7, 17, 27)
        font-size: 14px
      .pic-wrapper
        width: 100%
        overflow: hidden
        white-space: nowrap
        .pic-list
          font-size: 0
          .pic-item
            display: inline-block
            margin-right: 6px
            width: 120px
            height: 90px
            &:last-child
              margin: 0
    .info
      padding: 18px 18px 0 18px
      color: rgb(7, 17, 27)
      .title
        padding-bottom: 12px
        line-height: 14px
        border-1px(rgba(7, 17, 27, 0.1))
        font-size: 14px
      .info-item
        padding: 16px 12px
        line-height: 16px
        border-1px(rgba(7, 17, 27, 0.1))
        font-size: 12px
        &:last-child
          border-none()

    .chat-float-btn
      position: fixed
      right: 16px
      bottom: 80px
      width: 50px
      height: 50px
      background: linear-gradient(135deg, rgb(240, 20, 20), rgb(255, 100, 100))
      border-radius: 50%
      display: flex
      align-items: center
      justify-content: center
      box-shadow: 0 4px 12px rgba(240, 20, 20, 0.4)
      z-index: 100

      .icon-message
        font-size: 24px
        color: #fff

      .chat-badge
        position: absolute
        top: -2px
        right: -2px
        min-width: 18px
        height: 18px
        line-height: 18px
        background: rgb(255, 153, 0)
        color: #fff
        font-size: 10px
        border-radius: 9px
        text-align: center
        padding: 0 5px

    .chat-mask
      position: fixed
      top: 0
      left: 0
      right: 0
      bottom: 0
      background: rgba(7, 17, 27, 0.6)
      z-index: 199

    .chat-panel
      position: fixed
      top: 0
      right: 0
      bottom: 0
      width: 100%
      background: #f3f5f7
      z-index: 200
      display: flex
      flex-direction: column

      .chat-header
        height: 48px
        background: #fff
        display: flex
        align-items: center
        padding: 0 12px
        border-bottom: 1px solid rgba(7, 17, 27, 0.1)

        .back-btn
          flex: 0 0 30px
          font-size: 20px
          color: rgb(7, 17, 27)

        .chat-title
          flex: 1
          text-align: center
          font-size: 16px
          font-weight: 700
          color: rgb(7, 17, 27)

      .chat-content
        flex: 1
        overflow: hidden
        padding: 12px

        .chat-messages
          .message-item
            display: flex
            margin-bottom: 16px

            &.self
              flex-direction: row-reverse

            .avatar
              flex: 0 0 36px
              width: 36px
              height: 36px
              margin: 0 10px

              img
                width: 100%
                height: 100%
                border-radius: 50%

            .message-content
              max-width: 70%
              display: flex
              flex-direction: column

              .bubble
                padding: 10px 14px
                background: #fff
                border-radius: 4px
                font-size: 14px
                color: rgb(7, 17, 27)
                line-height: 20px
                word-break: break-all

            &.self
              .message-content
                align-items: flex-end

                .bubble
                  background: rgb(0, 160, 220)
                  color: #fff

              .time
                align-self: flex-end

            .time
              margin-top: 4px
              font-size: 10px
              color: rgb(147, 153, 159)

      .chat-footer
        height: 50px
        background: #fff
        display: flex
        align-items: center
        padding: 0 12px
        border-top: 1px solid rgba(7, 17, 27, 0.1)

        .input-wrapper
          flex: 1
          margin-right: 10px

          input
            width: 100%
            height: 34px
            padding: 0 12px
            border: 1px solid rgba(7, 17, 27, 0.1)
            border-radius: 17px
            font-size: 14px
            color: rgb(7, 17, 27)
            outline: none

            &::placeholder
              color: rgb(147, 153, 159)

            &:focus
              border-color: rgba(0, 160, 220, 0.5)

        .send-btn
          flex: 0 0 60px
          height: 34px
          line-height: 34px
          text-align: center
          background: rgb(0, 160, 220)
          color: #fff
          font-size: 14px
          border-radius: 17px

  .slide-right-enter-active, .slide-right-leave-active
    transition: all 0.3s

  .slide-right-enter, .slide-right-leave-active
    transform: translateX(100%)

  .fade-enter-active, .fade-leave-active
    transition: opacity 0.3s

  .fade-enter, .fade-leave-active
    opacity: 0
</style>