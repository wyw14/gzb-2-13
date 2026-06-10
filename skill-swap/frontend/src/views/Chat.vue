<template>
  <div class="chat-page">
    <div class="tabs-header">
      <div class="tabs">
        <div
          v-for="tab in tabs"
          :key="tab.key"
          class="tab-item"
          :class="{ active: activeTab === tab.key }"
          @click="switchTab(tab.key)"
        >
          <el-icon><component :is="tab.icon" /></el-icon>
          <span>{{ tab.label }}</span>
          <el-badge v-if="unreadCounts[tab.key] > 0" :value="unreadCounts[tab.key]" class="tab-badge" />
        </div>
      </div>
      <el-button v-if="activeTab !== 'chat'" type="text" @click="handleMarkAllRead" size="small">
        全部已读
      </el-button>
    </div>

    <div class="chat-layout">
      <div v-if="activeTab === 'chat'" class="sidebar">
        <div class="sidebar-header">
          <h3>聊天列表</h3>
        </div>
        <div class="conversation-list">
          <div
            v-for="conv in chatData"
            :key="conv.userId"
            class="conversation-item"
            :class="{ active: currentUserId === conv.userId }"
            @click="selectConversation(conv.userId)"
          >
            <el-avatar :src="conv.avatar" :size="48" />
            <div class="conv-info">
              <div class="conv-header">
                <span class="conv-name">{{ conv.username }}</span>
                <span class="conv-time">{{ formatTime(conv.lastMessageTime) }}</span>
              </div>
              <div class="conv-message">
                <span class="last-msg">{{ conv.lastMessage }}</span>
                <el-badge v-if="conv.unreadCount > 0" :value="conv.unreadCount" class="unread-badge" />
              </div>
            </div>
          </div>
          <el-empty v-if="chatData.length === 0" description="暂无聊天" />
        </div>
      </div>

      <div v-else class="notification-sidebar">
        <div class="sidebar-header">
          <h3>{{ currentTabLabel }}</h3>
        </div>
        <div class="notification-list">
          <div
            v-for="item in currentNotifications"
            :key="item.id"
            class="notification-item"
            :class="{ unread: !item.read }"
            @click="handleNotificationClick(item)"
          >
            <div class="notification-icon" :class="activeTab">
              <el-icon><component :is="getNotificationIcon(activeTab)" /></el-icon>
            </div>
            <div class="notification-content">
              <p class="notification-text">{{ item.content }}</p>
              <span class="notification-time">{{ formatTime(item.createdAt) }}</span>
              <div v-if="item.relatedData?.skills" class="notification-skills">
                <span class="skill-tag" v-for="s in item.relatedData.skills.teach" :key="'teach-' + s">{{ s }}</span>
                <span class="arrow">↔</span>
                <span class="skill-tag learn" v-for="s in item.relatedData.skills.learn" :key="'learn-' + s">{{ s }}</span>
              </div>
              <div v-if="item.relatedData?.rating" class="notification-rating">
                <el-rate :model-value="item.relatedData.rating" disabled size="small" />
              </div>
            </div>
            <div v-if="!item.read" class="unread-dot" />
          </div>
          <el-empty v-if="currentNotifications.length === 0" :description="'暂无' + currentTabLabel" />
        </div>
      </div>

      <div v-if="activeTab === 'chat'" class="chat-main">
        <div v-if="currentUser" class="chat-header">
          <el-avatar :src="currentUser.avatar" :size="40" />
          <span class="chat-username">{{ currentUser.username }}</span>
          <div class="header-actions">
            <el-button type="primary" size="small" @click="showExchangeDialog = true">
              <el-icon><Plus /></el-icon>发起交换
            </el-button>
          </div>
        </div>

        <div v-if="currentUserId" class="messages-container" ref="messagesContainer">
          <div v-for="msg in messages" :key="msg.id" class="message-row" :class="msg.senderId === myId ? 'sent' : 'received'">
            <el-avatar v-if="msg.senderId !== myId" :src="currentUser?.avatar" :size="32" />
            <div class="chat-bubble" :class="msg.senderId === myId ? 'sent' : 'received'">
              {{ msg.content }}
            </div>
          </div>
          <el-empty v-if="messages.length === 0" description="开始你们的对话吧" />
        </div>

        <div v-else class="chat-empty">
          <el-icon size="64"><ChatDotRound /></el-icon>
          <p>选择一个会话开始聊天</p>
        </div>

        <div v-if="currentUserId" class="chat-input-area">
          <el-input
            v-model="messageInput"
            placeholder="输入消息..."
            size="large"
            @keyup.enter="sendMessage"
          >
            <template #append>
              <el-button type="primary" @click="sendMessage" :loading="sending">
                <el-icon><Promotion /></el-icon>发送
              </el-button>
            </template>
          </el-input>
        </div>
      </div>

      <div v-else class="notification-detail">
        <div class="empty-detail">
          <el-icon size="64"><Bell /></el-icon>
          <p>点击左侧查看详情</p>
        </div>
      </div>
    </div>

    <el-dialog v-model="showExchangeDialog" title="发起技能交换" width="500px">
      <el-form :model="exchangeForm" label-position="top">
        <el-form-item label="你想教授的技能">
          <el-select v-model="exchangeForm.teachSkill" placeholder="选择你可以教的技能" style="width: 100%">
            <el-option v-for="s in myTeachSkills" :key="s.id" :label="s.name" :value="s.name" />
          </el-select>
        </el-form-item>
        <el-form-item label="你想学习的技能">
          <el-select v-model="exchangeForm.learnSkill" placeholder="选择你想要学习的技能" style="width: 100%">
            <el-option v-for="s in otherTeachSkills" :key="s.id" :label="s.name" :value="s.name" />
          </el-select>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="showExchangeDialog = false">取消</el-button>
        <el-button type="primary" @click="createExchange">确认发起</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, nextTick, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { messageAPI, skillAPI, exchangeAPI, authAPI, notificationAPI } from '../api'
import { useUserStore } from '../stores/user'
import { ElMessage } from 'element-plus'
import dayjs from 'dayjs'
import {
  ChatDotRound,
  Promotion,
  Switch,
  Bell,
  TrendCharts,
  Star,
  Plus
} from '@element-plus/icons-vue'

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()
const myId = userStore.user?.id

const tabs = [
  { key: 'chat', label: '普通聊天', icon: ChatDotRound },
  { key: 'exchange_request', label: '交换请求', icon: Switch },
  { key: 'progress', label: '进度提醒', icon: TrendCharts },
  { key: 'review', label: '评价提醒', icon: Star }
]

const activeTab = ref('chat')
const notifications = ref({
  chat: [],
  exchange_request: [],
  progress: [],
  review: []
})
const unreadCounts = ref({
  chat: 0,
  exchange_request: 0,
  progress: 0,
  review: 0
})

const conversations = ref([])
const messages = ref([])
const currentUserId = ref(null)
const currentUser = ref(null)
const messageInput = ref('')
const sending = ref(false)
const messagesContainer = ref(null)
const showExchangeDialog = ref(false)
const myTeachSkills = ref([])
const otherTeachSkills = ref([])
const exchangeForm = ref({
  teachSkill: '',
  learnSkill: ''
})

const chatData = computed(() => notifications.value.chat)
const currentNotifications = computed(() => notifications.value[activeTab.value] || [])
const currentTabLabel = computed(() => tabs.find(t => t.key === activeTab.value)?.label || '')

function getNotificationIcon(type) {
  const iconMap = {
  exchange_request: Switch,
  progress: TrendCharts,
  review: Star
  }
  return iconMap[type] || Bell
}

onMounted(async () => {
  await loadNotifications()
  if (route.params.userId) {
    await selectConversation(route.params.userId)
  }
})

watch(() => route.params.userId, async (newId) => {
  if (newId) {
    activeTab.value = 'chat'
    await selectConversation(newId)
  }
})

async function loadNotifications() {
  try {
    const res = await notificationAPI.getNotifications()
    notifications.value = res.data.grouped
    unreadCounts.value = res.data.unreadCounts
  } catch (e) {}
}

function switchTab(tab) {
  activeTab.value = tab
  if (tab !== 'chat') {
    currentUserId.value = null
  }
}

async function selectConversation(userId) {
  currentUserId.value = userId
  await loadMessages(userId)
  await loadNotifications()

  const userRes = await authAPI.getUser(userId)
  currentUser.value = userRes.data

  const [mySkills, otherSkills] = await Promise.all([
    skillAPI.getSkills({ userId: myId, type: 'teach' }),
    skillAPI.getSkills({ userId, type: 'teach' })
  ])
  myTeachSkills.value = mySkills.data
  otherTeachSkills.value = otherSkills.data
}

async function loadMessages(userId) {
  try {
    const res = await messageAPI.getMessages(userId)
    messages.value = res.data
    await nextTick()
    scrollToBottom()
  } catch (e) {}
}

async function sendMessage() {
  if (!messageInput.value.trim()) return
  try {
    sending.value = true
    await messageAPI.sendMessage({
      receiverId: currentUserId.value,
      content: messageInput.value.trim()
    })
    messageInput.value = ''
    await loadMessages(currentUserId.value)
    await loadNotifications()
  } catch (e) {
    ElMessage.error('发送失败')
  } finally {
    sending.value = false
  }
}

function scrollToBottom() {
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
  }
}

function formatTime(time) {
  const now = dayjs()
  const msgTime = dayjs(time)
  if (now.diff(msgTime, 'day') === 0) {
    return msgTime.format('HH:mm')
  } else if (now.diff(msgTime, 'day') === 1) {
    return '昨天'
  } else {
    return msgTime.format('MM-DD')
  }
}

async function createExchange() {
  try {
    await exchangeAPI.createExchange({
      partnerId: currentUserId.value,
      skills: {
        teach: [exchangeForm.value.teachSkill],
        learn: [exchangeForm.value.learnSkill]
      }
    })
    ElMessage.success('交换请求已发送')
    showExchangeDialog.value = false
    exchangeForm.value = { teachSkill: '', learnSkill: '' }
    await loadNotifications()
  } catch (e) {
    ElMessage.error('发起失败')
  }
}

async function handleNotificationClick(item) {
  if (!item.read) {
    try {
      await notificationAPI.markAsRead(item.id)
      item.read = true
      if (unreadCounts.value[activeTab.value] > 0) {
        unreadCounts.value[activeTab.value]--
      }
    } catch (e) {}
  }
  
  if (activeTab.value === 'exchange_request' && item.relatedId) {
    router.push('/exchanges')
  } else if (activeTab.value === 'progress' && item.relatedId) {
    router.push('/exchanges')
  } else if (activeTab.value === 'review' && item.relatedData?.reviewerId) {
    router.push(`/profile/${item.relatedData.reviewerId}`)
  }
}

async function handleMarkAllRead() {
  try {
    await notificationAPI.markAllAsRead(activeTab.value)
    currentNotifications.value.forEach(item => {
      item.read = true
    })
    unreadCounts.value[activeTab.value] = 0
    ElMessage.success('已全部标记为已读')
  } catch (e) {
    ElMessage.error('操作失败')
  }
}
</script>

<style scoped>
.chat-page {
  height: calc(100vh - 120px);
  display: flex;
  flex-direction: column;
}

.tabs-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: white;
  border-radius: 12px 12px 0 0;
  padding: 0 20px;
  border-bottom: 1px solid #eee;
}

.tabs {
  display: flex;
  gap: 8px;
}

.tab-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 16px 20px;
  cursor: pointer;
  color: #666;
  font-weight: 500;
  border-bottom: 2px solid transparent;
  margin-bottom: -1px;
  transition: all 0.2s;
  position: relative;
}

.tab-item:hover {
  color: #667eea;
}

.tab-item.active {
  color: #667eea;
  border-bottom-color: #667eea;
}

.tab-badge {
  margin-left: 4px;
}

.chat-layout {
  display: flex;
  flex: 1;
  background: white;
  border-radius: 0 0 12px 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.sidebar,
.notification-sidebar {
  width: 360px;
  border-right: 1px solid #eee;
  display: flex;
  flex-direction: column;
}

.sidebar-header {
  width: 320px;
}

.sidebar-header h3 {
  margin: 0;
  font-size: 18px;
  color: #333;
}

.sidebar-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
}

.conversation-list,
.notification-list {
  flex: 1;
  overflow-y: auto;
}

.conversation-item {
  display: flex;
  gap: 12px;
  padding: 16px 20px;
  cursor: pointer;
  transition: all 0.2s;
  border-bottom: 1px solid #f5f5f5;
}

.conversation-item:hover {
  background: #f5f7ff;
}

.conversation-item.active {
  background: #eef1ff;
}

.conv-info {
  flex: 1;
  min-width: 0;
}

.conv-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}

.conv-name {
  font-weight: 600;
  color: #333;
}

.conv-time {
  font-size: 12px;
  color: #999;
}

.conv-message {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.last-msg {
  color: #666;
  font-size: 13px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 180px;
}

.unread-badge {
  margin-left: 8px;
}

.notification-item {
  display: flex;
  gap: 12px;
  padding: 16px 20px;
  cursor: pointer;
  transition: all 0.2s;
  border-bottom: 1px solid #f5f5f5;
  position: relative;
}

.notification-item:hover {
  background: #f5f7ff;
}

.notification-item.unread {
  background: #f9faff;
}

.notification-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  font-size: 20px;
  color: white;
}

.notification-icon.exchange_request {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.notification-icon.progress {
  background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
}

.notification-icon.review {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.notification-content {
  flex: 1;
  min-width: 0;
}

.notification-text {
  margin: 0 0 6px 0;
  color: #333;
  font-size: 14px;
  line-height: 1.5;
}

.notification-time {
  font-size: 12px;
  color: #999;
}

.notification-skills {
  margin-top: 8px;
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.skill-tag {
  background: #e3f2fd;
  color: #1565c0;
  padding: 2px 10px;
  border-radius: 12px;
  font-size: 12px;
}

.skill-tag.learn {
  background: #f3e5f5;
  color: #7b1fa2;
}

.arrow {
  color: #999;
  font-size: 12px;
}

.notification-rating {
  margin-top: 8px;
}

.unread-dot {
  width: 8px;
  height: 8px;
  background: #f56c6c;
  border-radius: 50%;
  position: absolute;
  top: 20px;
  right: 16px;
}

.chat-main {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.chat-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px 24px;
  border-bottom: 1px solid #eee;
}

.chat-username {
  font-weight: 600;
  font-size: 16px;
  color: #333;
  flex: 1;
}

.messages-container {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
  background: #fafafa;
}

.message-row {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}

.message-row.sent {
  flex-direction: row-reverse;
}

.chat-bubble {
  max-width: 60%;
  padding: 12px 16px;
  border-radius: 16px;
  line-height: 1.5;
  word-break: break-word;
}

.chat-bubble.sent {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-top-right-radius: 4px;
}

.chat-bubble.received {
  background: white;
  color: #333;
  border-top-left-radius: 4px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.chat-empty,
.empty-detail {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #999;
  gap: 16px;
}

.chat-input-area {
  padding: 16px 24px;
  border-top: 1px solid #eee;
}

.notification-detail {
  flex: 1;
  display: flex;
  background: #fafafa;
}
</style>