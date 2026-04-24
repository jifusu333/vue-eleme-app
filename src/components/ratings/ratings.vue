<template>
  <div class="ratings" ref="ratings">
    <div class="ratings-content">
      <div class="overview">
        <div class="overview-left">
          <h1 class="score">{{seller.score}}</h1>
          <div class="title">综合评分</div>
          <div class="rank">高于周边商家{{seller.rankRate}}%</div>
        </div>
        <div class="overview-right">
          <div class="score-wrapper">
            <span class="title">服务态度</span>
            <star :size="36" :score="seller.serviceScore"></star>
            <span class="score">{{seller.serviceScore}}</span>
          </div>
          <div class="score-wrapper">
            <span class="title">商品评分</span>
            <star :size="36" :score="seller.foodScore"></star>
            <span class="score">{{seller.foodScore}}</span>
          </div>
          <div class="delivery-wrapper">
            <span class="title">送达时间</span>
            <span class="delivery">{{seller.deliveryTime}}分钟</span>
          </div>
        </div>
      </div>
      <split></split>
      <div class="add-rating-section">
        <div class="add-rating-btn" @click="toggleRatingPanel">
          <i class="icon-edit"></i>
          <span>发表评价</span>
        </div>
        <transition name="slide-down">
          <div class="rating-panel" v-show="showRatingPanel">
            <div class="rating-stars">
              <div class="star-title">整体评分</div>
              <div class="star-selector">
                <span v-for="i in 5" :key="i" class="star-item" 
                      @click="selectStar(i)" 
                      @mouseenter="hoverStar(i)"
                      @mouseleave="resetHover">
                  <i :class="getStarClass(i)"></i>
                </span>
                <span class="star-text">{{starText}}</span>
              </div>
            </div>
            <div class="rating-type">
              <span class="type-title">评价类型</span>
              <div class="type-options">
                <span class="type-item" :class="{'active': newRating.rateType === 0}" @click="selectRatingType(0)">好评</span>
                <span class="type-item" :class="{'active': newRating.rateType === 1}" @click="selectRatingType(1)">差评</span>
              </div>
            </div>
            <div class="rating-textarea">
              <textarea v-model="newRating.text" placeholder="写下您对本次消费的评价..."></textarea>
              <div class="textarea-footer">
                <span class="char-count">{{newRating.text.length}}/200</span>
              </div>
            </div>
            <div class="rating-actions">
              <span class="cancel-btn" @click="cancelRating">取消</span>
              <span class="submit-btn" @click="submitRating">提交评价</span>
            </div>
          </div>
        </transition>
      </div>
      <split></split>
      <ratingselect @select="selectRating" @toggle="toggleContent" :selectType="selectType" :onlyContent="onlyContent"
                    :ratings="ratings"></ratingselect>
      <div class="rating-wrapper">
        <ul>
          <li v-for="(rating, index) in ratings" v-show="needShow(rating.rateType, rating.text)" class="rating-item" :class="{'is-new': rating.isNew}">
            <div class="avatar">
              <img width="28" height="28" :src="rating.avatar">
            </div>
            <div class="content">
              <h1 class="name">
                {{rating.username}}
                <span class="new-badge" v-if="rating.isNew">最新</span>
              </h1>
              <div class="star-wrapper">
                <star :size="24" :score="rating.score"></star>
                <span class="delivery" v-show="rating.deliveryTime">{{rating.deliveryTime}}</span>
              </div>
              <p class="text">{{rating.text}}</p>
              <div class="recommend" v-show="rating.recommend && rating.recommend.length">
                <span class="icon-thumb_up"></span>
                <span class="item" v-for="item in rating.recommend">{{item}}</span>
              </div>
              <div class="time">
                {{rating.rateTime | formatDate}}
              </div>
            </div>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
  import BScroll from 'better-scroll';
  import {formatDate} from 'common/js/date';
  import star from 'components/star/star';
  import ratingselect from 'components/ratingselect/ratingselect';
  import split from 'components/split/split';
  const response = require('../../common/data/ratings.json');

  const ALL = 2;
  const ERR_OK = 0;

  export default {
    props: {
      seller: {
        type: Object
      }
    },
    data() {
      return {
        ratings: [],
        selectType: ALL,
        onlyContent: true,
        showRatingPanel: false,
        newRating: {
          score: 5,
          rateType: 0,
          text: ''
        },
        hoverScore: 0
      };
    },
    computed: {
      starText() {
        const texts = ['', '非常差', '差', '一般', '好', '非常好'];
        const displayScore = this.hoverScore > 0 ? this.hoverScore : this.newRating.score;
        return texts[displayScore] || '';
      }
    },
    created() {
      // this.$http.get('/api/ratings').then((response) => {
      //   response = response.body;
      //   if (response.errno === ERR_OK) {
      //     this.ratings = response.data;
      //     this.$nextTick(() => {
      //       this.scroll = new BScroll(this.$refs.ratings, {
      //         click: true
      //       });
      //     });
      //   }
      // });

      if (response.errno === ERR_OK) {
        this.ratings = response.data;
        this.$nextTick(() => {
          this.scroll = new BScroll(this.$refs.ratings, {
            click: true
          });
        });
      }
    },
    methods: {
      needShow(type, text) {
        if (this.onlyContent && !text) {
          return false;
        }
        if (this.selectType === ALL) {
          return true;
        } else {
          return type === this.selectType;
        }
      },
      selectRating(type) {
        this.selectType = type;
        this.$nextTick(() => {
          this.scroll.refresh();
        });
      },
      toggleContent() {
        this.onlyContent = !this.onlyContent;
        this.$nextTick(() => {
          this.scroll.refresh();
        });
      },
      toggleRatingPanel() {
        this.showRatingPanel = !this.showRatingPanel;
        this.$nextTick(() => {
          if (this.scroll) {
            this.scroll.refresh();
          }
        });
      },
      selectStar(score) {
        this.newRating.score = score;
      },
      hoverStar(score) {
        this.hoverScore = score;
      },
      resetHover() {
        this.hoverScore = 0;
      },
      getStarClass(starIndex) {
        const displayScore = this.hoverScore > 0 ? this.hoverScore : this.newRating.score;
        return starIndex <= displayScore ? 'icon-star' : 'icon-star_border';
      },
      selectRatingType(type) {
        this.newRating.rateType = type;
      },
      cancelRating() {
        this.showRatingPanel = false;
        this.newRating = {
          score: 5,
          rateType: 0,
          text: ''
        };
      },
      submitRating() {
        if (!this.newRating.text.trim()) {
          window.alert('请输入评价内容');
          return;
        }
        if (this.newRating.text.length > 200) {
          window.alert('评价内容不能超过200字');
          return;
        }

        const newRating = {
          username: '用户****',
          rateTime: Date.now(),
          deliveryTime: '',
          score: this.newRating.score,
          rateType: this.newRating.rateType,
          text: this.newRating.text,
          avatar: 'http://static.galileo.xiaojukeji.com/static/tms/default_header.png',
          recommend: [],
          isNew: true
        };

        this.ratings.forEach(r => {
          r.isNew = false;
        });

        this.ratings.unshift(newRating);

        this.showRatingPanel = false;
        this.newRating = {
          score: 5,
          rateType: 0,
          text: ''
        };

        this.$nextTick(() => {
          if (this.scroll) {
            this.scroll.refresh();
          }
        });

        window.alert('评价提交成功！');
      }
    },
    filters: {
      formatDate(time) {
        let date = new Date(time);
        return formatDate(date, 'yyyy-MM-dd hh:mm');
      }
    },
    components: {
      star,
      split,
      ratingselect
    }
  };
</script>

<style lang="stylus" rel="stylesheet/stylus">
  @import "../../common/stylus/mixin.styl"

  .ratings
    position: absolute
    top: 174px
    bottom: 0
    left: 0
    width: 100%
    overflow: hidden
    .overview
      display: flex
      padding: 18px 0
      .overview-left
        flex: 0 0 137px
        padding: 6px 0
        width: 137px
        border-right: 1px solid rgba(7, 17, 27, 0.1)
        text-align: center
        @media only screen and (max-width: 320px)
          flex: 0 0 120px
          width: 120px
        .score
          margin-bottom: 6px
          line-height: 28px
          font-size: 24px
          color: rgb(255, 153, 0)
        .title
          margin-bottom: 8px
          line-height: 12px
          font-size: 12px
          color: rgb(7, 17, 27)
        .rank
          line-height: 10px
          font-size: 10px
          color: rgb(147, 153, 159)
      .overview-right
        flex: 1
        padding: 6px 0 6px 24px
        @media only screen and (max-width: 320px)
          padding-left: 6px
        .score-wrapper
          margin-bottom: 8px
          font-size: 0
          .title
            display: inline-block
            line-height: 18px
            vertical-align: top
            font-size: 12px
            color: rgb(7, 17, 27)
          .star
            display: inline-block
            margin: 0 12px
            vertical-align: top
          .score
            display: inline-block
            line-height: 18px
            vertical-align: top
            font-size: 12px
            color: rgb(255, 153, 0)
        .delivery-wrapper
          font-size: 0
          .title
            line-height: 18px
            font-size: 12px
            color: rgb(7, 17, 27)
          .delivery
            margin-left: 12px
            font-size: 12px
            color: rgb(147, 153, 159)
    .rating-wrapper
      padding: 0 18px
      .rating-item
        display: flex
        padding: 18px 0
        border-1px(rgba(7, 17, 27, 0.1))
        .avatar
          flex: 0 0 28px
          width: 28px
          margin-right: 12px
          img
            border-radius: 50%
        .content
          position: relative
          flex: 1
          .name
            margin-bottom: 4px
            line-height: 12px
            font-size: 10px
            color: rgb(7, 17, 27)
          .star-wrapper
            margin-bottom: 6px
            font-size: 0
            .star
              display: inline-block
              margin-right: 6px
              vertical-align: top
            .delivery
              display: inline-block
              vertical-align: top
              line-height: 12px
              font-size: 10px
              color: rgb(147, 153, 159)
          .text
            margin-bottom: 8px
            line-height: 18px
            color: rgb(7, 17, 27)
            font-size: 12px
          .recommend
            line-height: 16px
            font-size: 0
            .icon-thumb_up, .item
              display: inline-block
              margin: 0 8px 4px 0
              font-size: 9px
            .icon-thumb_up
              color: rgb(0, 160, 220)
            .item
              padding: 0 6px
              border: 1px solid rgba(7, 17, 27, 0.1)
              border-radius: 1px
              color: rgb(147, 153, 159)
              background: #fff
          .time
            position: absolute
            top: 0
            right: 0
            line-height: 12px
            font-size: 10px
            color: rgb(147, 153, 159)

        &.is-new
          background: rgba(240, 20, 20, 0.03)
          margin: 0 -18px
          padding-left: 18px
          padding-right: 18px
          border-left: 3px solid rgb(240, 20, 20)

          .content
            .name
              .new-badge
                display: inline-block
                padding: 0 6px
                margin-left: 8px
                background: linear-gradient(135deg, rgb(240, 20, 20), rgb(255, 100, 100))
                color: #fff
                font-size: 8px
                border-radius: 2px
                vertical-align: middle

    .add-rating-section
      padding: 0 18px

      .add-rating-btn
        display: flex
        align-items: center
        justify-content: center
        padding: 12px 0
        color: rgb(0, 160, 220)
        font-size: 14px

        .icon-edit
          margin-right: 6px

      .rating-panel
        padding: 12px 0
        border-top: 1px solid rgba(7, 17, 27, 0.1)

        .rating-stars
          display: flex
          align-items: center
          margin-bottom: 12px

          .star-title
            font-size: 12px
            color: rgb(7, 17, 27)
            margin-right: 12px

          .star-selector
            display: flex
            align-items: center

            .star-item
              margin-right: 4px

              .icon-star
                color: rgb(255, 153, 0)
                font-size: 20px

              .icon-star_border
                color: rgb(147, 153, 159)
                font-size: 20px

            .star-text
              margin-left: 8px
              font-size: 12px
              color: rgb(255, 153, 0)

        .rating-type
          display: flex
          align-items: center
          margin-bottom: 12px

          .type-title
            font-size: 12px
            color: rgb(7, 17, 27)
            margin-right: 12px

          .type-options
            display: flex

            .type-item
              padding: 4px 12px
              border: 1px solid rgba(7, 17, 27, 0.1)
              border-radius: 12px
              font-size: 12px
              color: rgb(147, 153, 159)
              margin-right: 8px

              &.active
                background: rgba(240, 20, 20, 0.1)
                border-color: rgba(240, 20, 20, 0.5)
                color: rgb(240, 20, 20)

        .rating-textarea
          margin-bottom: 12px

          textarea
            width: 100%
            height: 80px
            padding: 10px
            border: 1px solid rgba(7, 17, 27, 0.1)
            border-radius: 4px
            font-size: 14px
            color: rgb(7, 17, 27)
            resize: none
            outline: none

            &::placeholder
              color: rgb(147, 153, 159)

            &:focus
              border-color: rgba(0, 160, 220, 0.5)

          .textarea-footer
            display: flex
            justify-content: flex-end
            margin-top: 6px

            .char-count
              font-size: 10px
              color: rgb(147, 153, 159)

        .rating-actions
          display: flex
          justify-content: flex-end

          .cancel-btn
            padding: 8px 20px
            font-size: 14px
            color: rgb(147, 153, 159)
            margin-right: 12px

          .submit-btn
            padding: 8px 20px
            background: rgb(240, 20, 20)
            color: #fff
            font-size: 14px
            border-radius: 16px

  .slide-down-enter-active, .slide-down-leave-active
    transition: all 0.3s

  .slide-down-enter, .slide-down-leave-active
    max-height: 0
    opacity: 0
    overflow: hidden
</style>
