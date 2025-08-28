<!-- ClientBox.vue - 游戏房间卡片组件 -->
<template>
    <div :class="['card', getRoomStatusClass()]">
        <!-- 房间头部 -->
        <div class="room-header">
            <div :class="['room-icon', getRoomIconClass()]">
                <img 
                    v-if="isVRRoom" 
                    src="../assets/image/Frame.svg" 
                    alt="VR图标" 
                    class="icon-image"
                />
                <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/>
                </svg>
            </div>
            <div class="room-title">
                <span v-if="isVRRoom">VR机4</span>
                <span v-else>房间: {{ getRoomName() }}</span>
            </div>
        </div>

        <!-- 房间信息 -->
        <div class="room-info">
            <div class="info-row">
                <span class="label">端口:</span>
                <span class="value">{{ getPort() }}</span>
            </div>
            <div class="info-row">
                <span class="label">状态:</span>
                <span class="value">{{ getStatusText() }}</span>
            </div>
            <div v-if="!isVRRoom" class="info-row">
                <span class="label">游戏:</span>
                <span class="value">{{ getGameName() }}</span>
            </div>
        </div>

        <!-- 玩家姓名输入 (仅VR状态显示) -->
        <div v-if="isVRRoom" class="room-input">
            <div class="info-row">
                <span class="label">姓名:</span>
                <div class="name-input-container">
                    <input 
                        type="text" 
                        v-model="clientLabel"
                        placeholder="请输入姓名"
                        class="name-input"
                        @keyup.enter="handleNameSubmit"
                    />
                </div>
            </div>
        </div>

        <!-- 操作按钮 -->
        <div class="room-actions">
            <button 
                :class="['action-btn', 'join-btn', getJoinButtonClass()]"
                @click="handleJoinGame"
            >
                进行游戏
            </button>
            <button 
                :class="['action-btn', 'close-btn', getCloseButtonClass()]"
                @click="handleCloseRoom"
            >
                关闭房间
            </button>
        </div>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
    client: {
        type: Object,
        required: true
    }
});

const emit = defineEmits(['labelSubmitted', 'join', 'quit']);

const clientLabel = ref('');

// 根据客户端状态确定房间状态
// idle -> offline (灰色), connected -> online (绿色), joined_game -> vr (黄色)
const getRoomStatus = () => {
    const status = props.client.status;
    switch (status) {
        case 'joined_game': return 'selected';
        case 'connected': return 'online';
        default: return 'offline';
    }
};

const getRoomStatusClass = () => {
    return `room-${getRoomStatus()}`;
};

const getRoomIconClass = () => {
    return `icon-${getRoomStatus()}`;
};

const isVRRoom = computed(() => {
    return getRoomStatus() === 'vr';
});

const getRoomName = () => {
    return props.client.roomID || 'fasfa';
};

const getPort = () => {
    return '10000';
};

const getStatusText = () => {
    return 'lobby';
};

const getGameName = () => {
    return '太空之战';
};

const getJoinButtonClass = () => {
    return `btn-${getRoomStatus()}`;
};

const getCloseButtonClass = () => {
    return `btn-${getRoomStatus()}`;
};

// 处理加入游戏
const handleJoinGame = () => {
    emit('join', props.client.clientID);
};

// 处理关闭房间
const handleCloseRoom = () => {
    emit('quit', props.client.clientID);
};

// 提交玩家姓名
const handleNameSubmit = () => {
    if (clientLabel.value.trim()) {
        emit('labelSubmitted', clientLabel.value.trim(), props.client.clientID);
    }
};
</script>

<style scoped>
@import "../shared.css";


.info-row {
    display: flex;
    align-items: center;
    margin-bottom: 8px;
    font-size: 12px;
}

.label {
    color: rgba(255, 255, 255, 0.8);
    width: 40px;
    flex-shrink: 0;
}

.value {
    color: #ffffff;
    font-weight: 500;
}

.name-input-container {
    position: relative;
    display: flex;
    align-items: center;
    width: 100px;
}

.name-input {
    background: rgba(0, 0, 0, 0.3);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 4px;
    padding: 6px 8px;
    color: #ffffff;
    font-size: 12px;
    width: 100%;
    max-width: 100%;
    outline: none;
    transition: border-color 0.3s ease;
}

.name-input::placeholder {
    color: rgba(255, 255, 255, 0.4);
}

.name-input:focus {
    border-color: #ffaa00;
}

.room-actions {
    display: flex;
    gap: 6px;
}

.action-btn {
    flex: 1;
    padding: 6px 8px;
    border: 2px solid;
    border-radius: 6px;
    background: rgba(0, 0, 0, 0.2);
    color: #ffffff;
    font-size: 12px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
    outline: none;
}

/* 在线状态按钮 */
.btn-online.join-btn {
    border-color: #2d5944;
    background: linear-gradient(135deg, rgba(0, 255, 136, 0.2) 0%, rgba(0, 0, 0, 0.2) 100%);
}

.btn-online.join-btn:hover {
    background: linear-gradient(135deg, rgba(0, 255, 136, 0.3) 0%, rgba(0, 0, 0, 0.3) 100%);
    transform: translateY(-1px);
}

.btn-online.close-btn {
    border-color: rgba(255, 255, 255, 0.3);
}

.btn-online.close-btn:hover {
    border-color: rgba(255, 255, 255, 0.5);
    background: rgba(255, 255, 255, 0.1);
}

/* 离线状态按钮 */
.btn-offline.join-btn {
    border-color: #666666;
    background: linear-gradient(135deg, rgba(102, 102, 102, 0.2) 0%, rgba(0, 0, 0, 0.2) 100%);
    color: #666666;
    opacity: 0.6;
}

.btn-offline.close-btn {
    border-color: rgba(255, 255, 255, 0.2);
    color: #666666;
    opacity: 0.6;
}

/* VR状态按钮 */
.btn-selected.join-btn {
    border-color: #6d5930;
    background: linear-gradient(135deg, rgba(255, 170, 0, 0.2) 0%, rgba(0, 0, 0, 0.2) 100%);
}

.btn-selected.join-btn:hover {
    background: linear-gradient(135deg, rgba(255, 170, 0, 0.3) 0%, rgba(0, 0, 0, 0.3) 100%);
    transform: translateY(-1px);
}

.btn-selected.close-btn {
    border-color: rgba(255, 255, 255, 0.3);
}

.btn-selected.close-btn:hover {
    border-color: rgba(255, 255, 255, 0.5);
    background: rgba(255, 255, 255, 0.1);
}

</style>