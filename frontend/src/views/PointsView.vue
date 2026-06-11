<template>
  <div class="page-stack">
    <section class="stats-grid">
      <StatCard label="可兑换商品" :value="rewards.length" hint="库存权益" :icon="Gift" />
      <StatCard label="当前会员积分" :value="currentMember?.points || 0" hint="兑换前余额" :icon="WalletCards" />
      <StatCard label="积分流水" :value="records.length" hint="筛选会员记录" :icon="ListChecks" />
      <StatCard label="总库存" :value="totalStock" hint="剩余兑换份数" :icon="PackageCheck" />
    </section>

  <div class="content-grid two-columns">
    <section class="panel">
      <div class="panel-header">
        <h2>兑换商品</h2>
        <select v-model.number="selectedMemberId" @change="loadRecords">
          <option v-for="member in members" :key="member.id" :value="member.id">
            {{ member.name }} · {{ member.points }}分
          </option>
        </select>
      </div>
      <div class="card-grid">
        <article v-for="reward in rewards" :key="reward.id" class="reward-card">
          <div>
            <strong>{{ reward.title }}</strong>
            <span>{{ reward.description }}</span>
          </div>
          <div class="reward-meta">
            <b>{{ reward.points_cost }} 分</b>
            <span>库存 {{ reward.stock }}</span>
          </div>
          <div class="reward-balance" :class="getRewardStatusClass(reward)">
            {{ getRewardBalanceText(reward) }}
          </div>
          <button 
            class="secondary-button" 
            :disabled="!canRedeem(reward)"
            :class="{ disabled: !canRedeem(reward) }"
            @click="redeem(reward)"
          >
            {{ getRedeemButtonText(reward) }}
          </button>
        </article>
      </div>
    </section>

    <section class="panel">
      <div class="panel-header">
        <h2>积分记录</h2>
      </div>
      <MessageBanner :message="message" :type="messageType" />
      <form class="inline-form" @submit.prevent="adjust">
        <input v-model.number="adjustForm.change" type="number" placeholder="积分变动，如 100" />
        <input v-model="adjustForm.note" placeholder="原因，如 购买水果" />
        <button class="primary-button" type="submit">记一笔</button>
      </form>
      <div class="timeline">
        <article v-for="record in records" :key="record.id" class="timeline-item">
          <div>
            <strong>{{ record.note }}</strong>
            <span>{{ record.created_at }}</span>
          </div>
          <b :class="{ negative: record.change < 0 }">{{ record.change > 0 ? '+' : '' }}{{ record.change }}</b>
        </article>
      </div>
    </section>
  </div>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { Gift, ListChecks, PackageCheck, WalletCards } from 'lucide-vue-next'

import { fallbackMembers, fallbackRecords, fallbackRewards } from '../api/fallback'
import { memberApi } from '../api/members'
import { pointApi } from '../api/points'
import MessageBanner from '../components/MessageBanner.vue'
import StatCard from '../components/StatCard.vue'
import { keepList } from '../utils/dataState'

const rewards = ref([...fallbackRewards])
const members = ref([...fallbackMembers])
const records = ref([...fallbackRecords])
const selectedMemberId = ref(1)
const message = ref('')
const messageType = ref('success')
const adjustForm = reactive({ change: 100, note: '购买水果获得积分' })

const currentMember = computed(() => members.value.find((member) => member.id === selectedMemberId.value))
const totalStock = computed(() => rewards.value.reduce((sum, reward) => sum + reward.stock, 0))

function canRedeem(reward) {
  if (!currentMember.value) return false
  return currentMember.value.points >= reward.points_cost && reward.stock > 0
}

function hasEnoughPoints(reward) {
  if (!currentMember.value) return false
  return currentMember.value.points >= reward.points_cost
}

function hasStock(reward) {
  return reward.stock > 0
}

function getPointsNeeded(reward) {
  if (!currentMember.value) return 0
  return Math.max(0, reward.points_cost - currentMember.value.points)
}

function getRemainingPoints(reward) {
  if (!currentMember.value) return 0
  return currentMember.value.points - reward.points_cost
}

function getRewardBalanceText(reward) {
  const soldOut = !hasStock(reward)
  const noPoints = !hasEnoughPoints(reward)
  if (soldOut && noPoints) {
    return `已售完，还差 ${getPointsNeeded(reward)} 积分`
  }
  if (soldOut) {
    return '已售完'
  }
  if (noPoints) {
    return `还差 ${getPointsNeeded(reward)} 积分`
  }
  return `兑换后余额: ${getRemainingPoints(reward)} 分`
}

function getRewardStatusClass(reward) {
  const soldOut = !hasStock(reward)
  const noPoints = !hasEnoughPoints(reward)
  if (soldOut && noPoints) {
    return 'insufficient'
  }
  if (soldOut) {
    return 'sold-out'
  }
  if (noPoints) {
    return 'insufficient'
  }
  return ''
}

function getRedeemButtonText(reward) {
  const soldOut = !hasStock(reward)
  const noPoints = !hasEnoughPoints(reward)
  if (soldOut && noPoints) {
    return '已售完，积分不足'
  }
  if (soldOut) {
    return '已售完'
  }
  if (noPoints) {
    return '积分不足'
  }
  return '兑换'
}

async function loadRecords() {
  const recordList = await pointApi.records(selectedMemberId.value).catch(() => fallbackRecords)
  records.value = keepList(recordList, records.value)
}

async function loadData() {
  const [rewardList, memberList] = await Promise.all([
    pointApi.rewards().catch(() => fallbackRewards),
    memberApi.list().catch(() => fallbackMembers),
  ])
  rewards.value = keepList(rewardList, rewards.value)
  members.value = keepList(memberList, members.value)
  selectedMemberId.value = memberList[0]?.id || 1
  await loadRecords()
}

async function redeem(reward) {
  try {
    const result = await pointApi.redeem({ member_id: selectedMemberId.value, reward_id: reward.id })
    message.value = `兑换成功！兑换 ${reward.title}，剩余积分: ${result.remaining_points} 分`
    messageType.value = 'success'
    await loadData()
  } catch (error) {
    message.value = error.message
    messageType.value = 'error'
  }
}

async function adjust() {
  try {
    await pointApi.adjust({
      member_id: selectedMemberId.value,
      change: adjustForm.change,
      note: adjustForm.note,
    })
    message.value = '积分记录已保存'
    messageType.value = 'success'
    await loadData()
  } catch (error) {
    message.value = error.message
    messageType.value = 'error'
  }
}

onMounted(loadData)
</script>
