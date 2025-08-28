<!-- ServerBox.vue - 服务器房间卡片组件 -->
<template>
    <div class="card room-online">
        <!-- 房间头部 -->
        <div class="room-header">
            <div class="room-icon">
                <img 
                    src="../assets/image/Frame.svg" 
                    alt="VR图标" 
                    class="icon-image"
                />
            </div>
            <div class="room-title">
                <span>VR机4</span>
            </div>
        </div>

        <!-- 房间信息 -->
        <div class="room-info">
            <div class="info-row">
                <span class="label">端口:</span>
                <span class="value">{{ server.serverPort || '10000' }}</span>
            </div>
            <div class="info-row">
                <span class="label">状态:</span>
                <span class="value">{{ getStatusText() }}</span>
            </div>
            <div class="info-row">
                <span class="label">姓名:</span>
                <div class="name-input-container">
                    <input 
                        type="text" 
                        v-model="playerName"
                        placeholder="请输入姓名"
                        class="name-input"
                        @keyup.enter="handleNameSubmit"
                    />
                    <img 
                        src="../assets/image/Frame-1.svg" 
                        alt="编辑图标" 
                        class="name-input-icon"
                    />
                </div>
            </div>
        </div>

        <!-- 操作按钮 -->
        <div class="room-actions">
            <button 
                class="action-btn join-btn"
                @click="handleStartGame"
            >
                进行游戏
            </button>
            <button 
                class="action-btn close-btn"
                @click="handleCloseRoom"
            >
                关闭房间
            </button>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
    server: {
        type: Object,
        required: true
    }
});

const emit = defineEmits(['start', 'close', 'nameSubmitted']);

const playerName = ref('');

const getStatusText = () => {
    return 'lobby';
};

// 处理开始游戏
const handleStartGame = () => {
    emit('start', props.server.roomID);
};

// 处理关闭房间
const handleCloseRoom = () => {
    emit('close', props.server.roomID);
};

// 提交玩家姓名
const handleNameSubmit = () => {
    if (playerName.value.trim()) {
        emit('nameSubmitted', playerName.value.trim(), props.server.roomID);
    }
};
</script>

<style scoped>
@import '../shared.css';




.room-icon {
    width: 20px;
    height: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    
}




.room-info {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.info-row {
    display: flex;
    align-items: center;
    margin-bottom: 5px;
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
    padding: 6px 30px 6px 8px;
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
    border-color: #00ff88;
}

.name-input-icon {
    position: absolute;
    right: 6px;
    width: 14px;
    height: 14px;
    opacity: 0.7;
    cursor: pointer;
    transition: opacity 0.3s ease;
}

.name-input-icon:hover {
    opacity: 1;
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

.join-btn {
    border-color: #2d5944;
    background: linear-gradient(135deg, rgba(0, 255, 136, 0.2) 0%, rgba(0, 0, 0, 0.2) 100%);
}

.join-btn:hover {
    background: linear-gradient(135deg, rgba(0, 255, 136, 0.3) 0%, rgba(0, 0, 0, 0.3) 100%);
    transform: translateY(-1px);
}

.close-btn {
    border-color: rgba(255, 255, 255, 0.3);
}

.close-btn:hover {
    border-color: rgba(255, 255, 255, 0.5);
    background: rgba(255, 255, 255, 0.1);
}

/* 响应式设计 */
@media (max-width: 768px) {
    .server-card {
        min-height: 140px;
        height: 140px; /* 固定高度 */
        padding: 8px;
    }
    
    .room-header {
        margin-bottom: 8px;
    }
    
    .room-title {
        font-size: 13px;
    }
    
    .info-row {
        margin-bottom: 6px;
        font-size: 11px;
    }
    
    .name-input-container {
        width: 80px;
    }
    
    .name-input {
        width: 80px;
        padding: 4px 25px 4px 6px;
        font-size: 11px;
    }
    
    .name-input-icon {
        width: 12px;
        height: 12px;
        right: 4px;
    }
    
    .action-btn {
        padding: 4px 6px;
        font-size: 11px;
    }
}

@media (max-width: 480px) {
    .server-card {
        min-height: 120px;
        height: 120px; /* 固定高度 */
        padding: 6px;
    }
    
    .room-header {
        margin-bottom: 6px;
    }
    
    .room-title {
        font-size: 12px;
    }
    
    .info-row {
        margin-bottom: 4px;
        font-size: 10px;
    }
    
    .label {
        width: 35px;
    }
    
    .name-input-container {
        width: 70px;
    }
    
    .name-input {
        width: 70px;
        padding: 3px 20px 3px 5px;
        font-size: 10px;
    }
    
    .name-input-icon {
        width: 10px;
        height: 10px;
        right: 3px;
    }
    
    .action-btn {
        padding: 3px 5px;
        font-size: 10px;
    }
    
    .room-actions {
        gap: 4px;
    }
}
</style>