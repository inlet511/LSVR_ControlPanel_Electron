<template>
    <button 
        class="game-button"
        :class="{ active: isActive }"
        @click="handleClick" 
        :data-game-id="config.gameId"
    >
        <div class="game-icon">
            <img src="../assets/image/Group 1142814711.svg" alt="游戏" class="icon" />
        </div>
        <div class="game-name">{{ config.displayName }}</div>
    </button>
</template>
<script setup>
const props = defineProps({
    config:{
        type: Object,
        required: true,
        validator: value =>{
            return 'gameId' in value && 'displayName' in value
        }
    },
    isActive: {
        type: Boolean,
        default: false
    }
})

const emit = defineEmits(['game-start'])

const handleClick = ()=>{
    emit('game-start', props.config.gameId)
}
</script>

<style scoped>
.game-button {
    width: 100%;
    padding: 15px;
    margin-bottom: 10px;
    background: rgba(0, 212, 255, 0.1);
    border: 1px solid rgba(0, 212, 255, 0.3);
    border-radius: 6px;
    color: #ffffff;
    cursor: pointer;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    gap: 10px;
}

.game-button:hover {
    background: rgba(0, 212, 255, 0.2);
    border-color: #00d4ff;
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(0, 212, 255, 0.2);
}

.game-button.active {
    background: rgba(0, 255, 127, 0.2);
    border-color: #00ff7f;
    box-shadow: 0 2px 8px rgba(0, 255, 127, 0.3);
}

.game-button.active:hover {
    background: rgba(0, 255, 127, 0.3);
    border-color: #00ff7f;
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(0, 255, 127, 0.4);
}

.game-icon {
    width: 20px;
    height: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.icon {
    width: 16px;
    height: 16px;
    filter: brightness(0) saturate(100%) invert(100%);
}

.game-name {
    font-size: 12px;
    font-weight: 600;
    flex: 1;
    text-align: left;
}
</style>