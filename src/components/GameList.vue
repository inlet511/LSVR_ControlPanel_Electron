<template>
    <div class="game-list-container">
        <div class="game-list-header">
            <div class="header-icon"></div>
            <h3 class="header-title">游戏列表</h3>
        </div>
        
        <div class="game-list">
            <GameButton 
                v-for="game in games" 
                :key="game.gameId"
                :config="game"
                :isActive="activeGameId === game.gameId"
                @game-start="handleGameStart"
            />
        </div>
        
        <button class="add-game-button" @click="handleAddGame">
            <span class="add-icon">+</span>
            新建游戏
        </button>
    </div>
</template>

<script setup>
import { ref } from 'vue'
import GameButton from './GameButton.vue'

const activeGameId = ref('game1')

const games = ref([
    { gameId: 'game1', displayName: '太空大战' },
    { gameId: 'game2', displayName: '迷宫寻宝' },
    { gameId: 'game3', displayName: '策略棋局' },
    { gameId: 'game4', displayName: '数字迷题' },
    { gameId: 'game5', displayName: '太空大战' },
    { gameId: 'game6', displayName: '迷宫寻宝' },
    { gameId: 'game7', displayName: '策略棋局' },
    { gameId: 'game8', displayName: '数字迷题' },
    { gameId: 'game9', displayName: '太空大战' }
])

const emit = defineEmits(['game-selected', 'add-game'])

const handleGameStart = (gameId) => {
    activeGameId.value = gameId
    emit('game-selected', gameId)
}

const handleAddGame = () => {
    emit('add-game')
}
</script>

<style scoped>
.game-list-container {
    width: 280px;
    height: 100vh;
    background: #2a2d3a;
    padding: 20px;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
}

.game-list-header {
    display: flex;
    align-items: center;
    margin-bottom: 20px;
    padding-bottom: 15px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.header-icon {
    width: 4px;
    height: 20px;
    background: #00d4ff;
    margin-right: 10px;
    border-radius: 2px;
}

.header-title {
    color: #ffffff;
    font-size: 16px;
    font-weight: 600;
    margin: 0;
}

.game-list {
    flex: 1;
    overflow-y: auto;
    margin-bottom: 20px;
}

.game-list::-webkit-scrollbar {
    width: 4px;
}

.game-list::-webkit-scrollbar-track {
    background: rgba(255, 255, 255, 0.1);
    border-radius: 2px;
}

.game-list::-webkit-scrollbar-thumb {
    background: rgba(0, 212, 255, 0.5);
    border-radius: 2px;
}

.add-game-button {
    width: 100%;
    padding: 12px;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 6px;
    color: #00d4ff;
    cursor: pointer;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    font-size: 12px;
    font-weight: 600;
}

.add-game-button:hover {
    background: rgba(0, 212, 255, 0.1);
    border-color: rgba(0, 212, 255, 0.3);
}

.add-icon {
    font-size: 16px;
    font-weight: bold;
}
</style>