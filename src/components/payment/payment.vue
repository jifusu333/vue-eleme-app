<template>
  <div class="payment" ref="payment">
    <div class="payment-header">
      <span class="back" @click="goBack">
        <i class="icon-arrow_lift"></i>
      </span>
      <span class="title">确认订单</span>
    </div>
    <div class="payment-content">
      <div class="section address-section">
        <div class="section-header">
          <span class="icon">
            <i class="icon-location"></i>
          </span>
          <span class="title">收货地址</span>
        </div>
        <div class="address-list" v-if="addresses.length > 0">
          <div class="address-item" :class="{'selected': selectedAddress.id === addr.id}" v-for="addr in addresses" :key="addr.id" @click="selectAddress(addr)">
            <div class="address-info">
              <div class="address-header">
                <span class="name">{{addr.name}}</span>
                <span class="phone">{{addr.phone}}</span>
                <span class="tag" v-if="addr.tag">{{addr.tag}}</span>
              </div>
              <div class="address-detail">{{addr.address}}</div>
            </div>
            <div class="check-icon" v-if="selectedAddress.id === addr.id">
              <i class="icon-check"></i>
            </div>
          </div>
        </div>
        <div class="no-address" v-else>
          <span>暂无收货地址，请添加</span>
        </div>
      </div>

      <div class="section goods-section">
        <div class="section-header">
          <span class="icon">
            <i class="icon-shopping_cart"></i>
          </span>
          <span class="title">配送商品</span>
        </div>
        <div class="goods-list">
          <div class="goods-item" v-for="food in selectFoods" :key="food.name">
            <div class="goods-info">
              <img class="goods-icon" :src="food.icon" />
              <div class="goods-detail">
                <div class="goods-name">{{food.name}}</div>
                <div class="goods-price">
                  <span>￥{{food.price}}</span>
                  <span class="goods-count">x{{food.count}}</span>
                </div>
              </div>
            </div>
            <div class="goods-total">
              ￥{{food.price * food.count}}
            </div>
          </div>
        </div>
      </div>

      <div class="section coupon-section">
        <div class="section-header" @click="toggleCouponPanel">
          <span class="icon">
            <i class="icon-decrease"></i>
          </span>
          <span class="title">优惠券</span>
          <span class="coupon-info">
            <span v-if="selectedCoupon">已选: -￥{{selectedCoupon.discount}}</span>
            <span v-else>选择优惠券</span>
          </span>
          <span class="arrow">
            <i class="icon-keyboard_arrow_right"></i>
          </span>
        </div>
        <transition name="slide">
          <div class="coupon-panel" v-show="showCouponPanel">
            <div class="coupon-list">
              <div class="coupon-item" :class="{'selected': selectedCoupon && selectedCoupon.id === coupon.id, 'disabled': !isCouponAvailable(coupon)}" v-for="coupon in coupons" :key="coupon.id" @click="selectCoupon(coupon)">
                <div class="coupon-left">
                  <div class="coupon-value">
                    <span class="currency">￥</span>
                    <span class="value">{{coupon.discount}}</span>
                  </div>
                  <div class="coupon-condition">满{{coupon.minPrice}}可用</div>
                </div>
                <div class="coupon-right">
                  <div class="coupon-name">{{coupon.name}}</div>
                  <div class="coupon-desc">{{coupon.description}}</div>
                  <div class="coupon-time">有效期至 {{coupon.validUntil}}</div>
                </div>
                <div class="coupon-check" v-if="selectedCoupon && selectedCoupon.id === coupon.id">
                  <i class="icon-check"></i>
                </div>
              </div>
              <div class="no-coupon" v-if="coupons.length === 0">
                <span>暂无可用优惠券</span>
              </div>
            </div>
          </div>
        </transition>
      </div>

      <div class="section price-section">
        <div class="price-row">
          <span class="price-label">商品小计</span>
          <span class="price-value">￥{{goodsTotal}}</span>
        </div>
        <div class="price-row">
          <span class="price-label">配送费</span>
          <span class="price-value">￥{{deliveryPrice}}</span>
        </div>
        <div class="price-row" v-if="selectedCoupon">
          <span class="price-label">优惠券</span>
          <span class="price-value discount">-￥{{selectedCoupon.discount}}</span>
        </div>
        <div class="price-row total">
          <span class="price-label">实付金额</span>
          <span class="price-value total-price">￥{{finalPrice}}</span>
        </div>
      </div>
    </div>

    <div class="payment-footer">
      <div class="price-info">
        <span class="total-label">合计:</span>
        <span class="total-price">￥{{finalPrice}}</span>
      </div>
      <div class="pay-btn" @click="confirmPay">
        确认支付
      </div>
    </div>

    <transition name="fade">
      <div class="mask" v-show="showPaySuccess" @click="closePaySuccess"></div>
    </transition>
    <transition name="slide-up">
      <div class="pay-success" v-show="showPaySuccess">
        <div class="success-icon">
          <i class="icon-check"></i>
        </div>
        <div class="success-title">支付成功</div>
        <div class="success-desc">感谢您的购买，订单已确认</div>
        <div class="success-btn" @click="goBack">返回</div>
      </div>
    </transition>
  </div>
</template>

<script>
import BScroll from 'better-scroll';
const addressResponse = require('../../common/data/addresses.json');
const couponResponse = require('../../common/data/coupons.json');

const ERR_OK = 0;

export default {
  data() {
    return {
      addresses: [],
      coupons: [],
      selectedAddress: {},
      selectedCoupon: null,
      showCouponPanel: false,
      showPaySuccess: false,
      selectFoods: [],
      deliveryPrice: 0,
      goodsTotal: 0
    };
  },
  computed: {
    finalPrice() {
      let total = this.goodsTotal + this.deliveryPrice;
      if (this.selectedCoupon) {
        total -= this.selectedCoupon.discount;
      }
      return total > 0 ? total : 0;
    }
  },
  created() {
    if (this.$route.query) {
      const foods = this.$route.query.foods;
      if (foods && typeof foods === 'string') {
        try {
          this.selectFoods = JSON.parse(decodeURIComponent(foods));
        } catch (e) {
          this.selectFoods = [];
        }
      }
      this.deliveryPrice = parseFloat(this.$route.query.deliveryPrice) || 0;
      this.goodsTotal = parseFloat(this.$route.query.goodsTotal) || 0;
    }

    if (addressResponse.errno === ERR_OK) {
      this.addresses = addressResponse.data;
      if (this.addresses.length > 0) {
        const defaultAddr = this.addresses.find(addr => addr.isDefault);
        this.selectedAddress = defaultAddr || this.addresses[0];
      }
    }

    if (couponResponse.errno === ERR_OK) {
      this.coupons = couponResponse.data;
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.scroll = new BScroll(this.$refs.payment, {
        click: true
      });
    });
  },
  methods: {
    goBack() {
      this.$router.push('/goods');
    },
    selectAddress(addr) {
      this.selectedAddress = addr;
    },
    toggleCouponPanel() {
      this.showCouponPanel = !this.showCouponPanel;
      this.$nextTick(() => {
        if (this.scroll) {
          this.scroll.refresh();
        }
      });
    },
    isCouponAvailable(coupon) {
      return this.goodsTotal >= coupon.minPrice;
    },
    selectCoupon(coupon) {
      if (!this.isCouponAvailable(coupon)) {
        return;
      }
      if (this.selectedCoupon && this.selectedCoupon.id === coupon.id) {
        this.selectedCoupon = null;
      } else {
        this.selectedCoupon = coupon;
      }
    },
    confirmPay() {
      if (!this.selectedAddress.id) {
        window.alert('请选择收货地址');
        return;
      }
      this.showPaySuccess = true;
    },
    closePaySuccess() {
      this.showPaySuccess = false;
    }
  }
};
</script>

<style lang="stylus" rel="stylesheet/stylus">
@import "../../common/stylus/mixin.styl"

.payment
  position: fixed
  top: 0
  left: 0
  right: 0
  bottom: 0
  background: #f3f5f7
  overflow: hidden
  padding-bottom: 50px

  .payment-header
    display: flex
    align-items: center
    height: 48px
    background: #fff
    padding: 0 12px
    border-bottom: 1px solid rgba(7, 17, 27, 0.1)

    .back
      flex: 0 0 30px
      font-size: 20px
      color: rgb(7, 17, 27)

    .title
      flex: 1
      text-align: center
      font-size: 16px
      font-weight: 700
      color: rgb(7, 17, 27)

  .payment-content
    position: absolute
    top: 48px
    bottom: 50px
    left: 0
    right: 0
    overflow: hidden

    .section
      background: #fff
      margin-bottom: 10px

      .section-header
        display: flex
        align-items: center
        padding: 12px 16px
        border-bottom: 1px solid rgba(7, 17, 27, 0.05)

        .icon
          margin-right: 8px
          color: rgb(240, 20, 20)
          font-size: 14px

        .title
          flex: 1
          font-size: 14px
          font-weight: 700
          color: rgb(7, 17, 27)

        .coupon-info
          font-size: 12px
          color: rgb(240, 20, 20)
          margin-right: 8px

        .arrow
          font-size: 12px
          color: rgb(147, 153, 159)

  .address-section
    .address-list
      padding: 0 16px

      .address-item
        display: flex
        align-items: center
        padding: 12px 0
        border-bottom: 1px solid rgba(7, 17, 27, 0.05)

        &:last-child
          border-bottom: none

        &.selected
          background: rgba(240, 20, 20, 0.05)

        .address-info
          flex: 1

          .address-header
            display: flex
            align-items: center
            margin-bottom: 6px

            .name
              font-size: 14px
              font-weight: 700
              color: rgb(7, 17, 27)
              margin-right: 12px

            .phone
              font-size: 12px
              color: rgb(147, 153, 159)
              margin-right: 12px

            .tag
              padding: 2px 6px
              background: rgba(240, 20, 20, 0.1)
              color: rgb(240, 20, 20)
              font-size: 10px
              border-radius: 2px

          .address-detail
            font-size: 12px
            color: rgb(147, 153, 159)
            line-height: 18px

        .check-icon
          flex: 0 0 20px
          font-size: 14px
          color: rgb(240, 20, 20)

    .no-address
      padding: 20px 16px
      text-align: center
      font-size: 12px
      color: rgb(147, 153, 159)

  .goods-section
    .goods-list
      padding: 0 16px

      .goods-item
        display: flex
        align-items: center
        padding: 12px 0
        border-bottom: 1px solid rgba(7, 17, 27, 0.05)

        &:last-child
          border-bottom: none

        .goods-info
          flex: 1
          display: flex
          align-items: center

          .goods-icon
            width: 40px
            height: 40px
            border-radius: 4px
            margin-right: 12px

          .goods-detail
            .goods-name
              font-size: 14px
              color: rgb(7, 17, 27)
              margin-bottom: 6px

            .goods-price
              font-size: 12px
              color: rgb(240, 20, 20)

              .goods-count
                color: rgb(147, 153, 159)
                margin-left: 4px

        .goods-total
          font-size: 14px
          font-weight: 700
          color: rgb(7, 17, 27)

  .coupon-section
    .coupon-panel
      .coupon-list
        padding: 0 16px

        .coupon-item
          display: flex
          align-items: center
          padding: 12px 0
          border-bottom: 1px solid rgba(7, 17, 27, 0.05)
          position: relative

          &:last-child
            border-bottom: none

          &.selected
            background: rgba(240, 20, 20, 0.05)

          &.disabled
            opacity: 0.5

            .coupon-left, .coupon-right
              opacity: 0.6

          .coupon-left
            flex: 0 0 80px
            background: linear-gradient(135deg, rgb(240, 20, 20), rgb(255, 100, 100))
            padding: 10px
            border-radius: 4px 0 0 4px
            position: relative

            &::before
              content: ''
              position: absolute
              top: 50%
              right: -4px
              width: 8px
              height: 8px
              background: #fff
              border-radius: 50%
              transform: translateY(-50%)

            .coupon-value
              text-align: center
              margin-bottom: 4px

              .currency
                font-size: 12px
                color: #fff
                font-weight: 700

              .value
                font-size: 24px
                color: #fff
                font-weight: 700

            .coupon-condition
              font-size: 10px
              color: rgba(255, 255, 255, 0.8)
              text-align: center

          .coupon-right
            flex: 1
            background: #fff
            padding: 10px 12px
            border-radius: 0 4px 4px 0
            border: 1px solid rgba(7, 17, 27, 0.1)
            border-left: none
            position: relative

            &::before
              content: ''
              position: absolute
              top: 50%
              left: -4px
              width: 8px
              height: 8px
              background: #f3f5f7
              border-radius: 50%
              transform: translateY(-50%)

            .coupon-name
              font-size: 14px
              font-weight: 700
              color: rgb(7, 17, 27)
              margin-bottom: 4px

            .coupon-desc
              font-size: 12px
              color: rgb(147, 153, 159)
              margin-bottom: 4px

            .coupon-time
              font-size: 10px
              color: rgb(147, 153, 159)

          .coupon-check
            position: absolute
            right: 8px
            top: 50%
            transform: translateY(-50%)
            font-size: 18px
            color: rgb(240, 20, 20)

        .no-coupon
          padding: 20px
          text-align: center
          font-size: 12px
          color: rgb(147, 153, 159)

  .price-section
    padding: 0 16px

    .price-row
      display: flex
      justify-content: space-between
      padding: 10px 0
      border-bottom: 1px solid rgba(7, 17, 27, 0.05)

      &:last-child
        border-bottom: none

      &.total
        font-weight: 700

      .price-label
        font-size: 14px
        color: rgb(7, 17, 27)

      .price-value
        font-size: 14px
        color: rgb(7, 17, 27)

        &.discount
          color: rgb(240, 20, 20)

        &.total-price
          color: rgb(240, 20, 20)
          font-size: 16px

  .payment-footer
    position: fixed
    bottom: 0
    left: 0
    right: 0
    height: 50px
    background: #fff
    display: flex
    align-items: center
    padding: 0 16px
    border-top: 1px solid rgba(7, 17, 27, 0.1)
    z-index: 100

    .price-info
      flex: 1

      .total-label
        font-size: 12px
        color: rgb(7, 17, 27)

      .total-price
        font-size: 18px
        font-weight: 700
        color: rgb(240, 20, 20)
        margin-left: 8px

    .pay-btn
      flex: 0 0 120px
      height: 36px
      line-height: 36px
      text-align: center
      background: rgb(240, 20, 20)
      color: #fff
      font-size: 14px
      font-weight: 700
      border-radius: 18px

  .mask
    position: fixed
    top: 0
    left: 0
    right: 0
    bottom: 0
    background: rgba(7, 17, 27, 0.6)
    z-index: 200

  .pay-success
    position: fixed
    top: 50%
    left: 50%
    transform: translate(-50%, -50%)
    width: 280px
    background: #fff
    border-radius: 8px
    padding: 24px
    z-index: 300
    text-align: center

    .success-icon
      width: 60px
      height: 60px
      margin: 0 auto 16px
      background: #00b43c
      border-radius: 50%
      display: flex
      align-items: center
      justify-content: center

      i
        font-size: 32px
        color: #fff

    .success-title
      font-size: 18px
      font-weight: 700
      color: rgb(7, 17, 27)
      margin-bottom: 8px

    .success-desc
      font-size: 12px
      color: rgb(147, 153, 159)
      margin-bottom: 20px

    .success-btn
      height: 36px
      line-height: 36px
      background: rgb(240, 20, 20)
      color: #fff
      font-size: 14px
      font-weight: 700
      border-radius: 18px

  .slide-enter-active, .slide-leave-active
    transition: all 0.3s

  .slide-enter, .slide-leave-active
    height: 0
    opacity: 0

  .fade-enter-active, .fade-leave-active
    transition: opacity 0.3s

  .fade-enter, .fade-leave-active
    opacity: 0

  .slide-up-enter-active, .slide-up-leave-active
    transition: all 0.3s

  .slide-up-enter, .slide-up-leave-active
    transform: translate(-50%, 0%)
    opacity: 0
</style>
