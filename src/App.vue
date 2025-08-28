<!-- VR太空河系统控制面板 -->
<template>
    <div class="control-panel">
        <!-- 顶部标题栏 -->
        <div class="header">
            <div class="logo">
                <img src="./assets/logo.png" alt="VR太空河系统控制面板" class="vr-icon" />
            </div>
        </div>

        <!-- 主要内容区域 -->
        <div class="main-content">
            <!-- 左侧游戏对象列表 -->
            <div class="left-panel">
                <div class="panel-header">
                    <img src="./assets/line.png" alt="绿色线" class="title-line" />
                    游戏对象
                </div>
                <div class="game-list">
                    <GameButton
                        v-for="game in games"
                        :key="game.gameId"
                        :config="game"
                        @game-start="startServerGame"                    
                    />
                    <!-- 新建游戏按钮 -->
                    <button class="new-game-button" @click="createNewGame">
                        <span class="plus-icon">+</span>
                        新建游戏
                    </button>
                </div>
            </div>

            <div class="auto-flex-container">
            <!-- 中间房间状态区域 -->
            <div class="center-panel">
                <div class="panel-header">
                    <img src="./assets/line.png" alt="绿色线" class="title-line" />
                    游戏列表
                </div>
                <div class="layout-grid">
                    <ClientBox
                        v-for="client in clients"
                        :key="client.clientID"
                        :client="client"
                        @join="joinRoom"
                        @quit="clientQuitGame"
                        @labelSubmitted="handleLabelSubmit"
                    />
                </div>
            </div>

            <!-- 右侧VR设备状态区域 -->
            <div class="right-panel">
                <div class="panel-header">
                    <img src="./assets/line.png" alt="绿色线" class="title-line" />
                    房间列表
                </div>
                <div class="layout-grid">
                    <ServerBox
                        v-for="server in servers"
                        :key="server.roomID"
                        :server="server"
                        :selected="selectedRoomID === server.roomID"
                        @select="selectRoom"
                        @close="closeRoom"
                        @start="startGame"
                    />
                </div>
            </div>

            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";
import ServerBox from "./components/ServerBox.vue";
import ClientBox from "./components/ClientBox.vue";
import GameButton from "./components/GameButton.vue";

const games = ref([]);
const events = ref([]);
const servers = ref([]);
const clients = ref([]);
const selectedRoomID = ref(null);
let ws = null;
var config = null;

const loadGames = async () => {
    try {
        config = await window.electronAPI.loadConfig();
        games.value = config.games;
    } catch (error) {
        console.error("Failed to load games:", error);
    }
};

// WebSocket处理
const setupWebSocket = async () => {
    if (config === null) {
        config = await window.electronAPI.loadConfig();
    }

    ws = new WebSocket(`ws://${config.webSocketServerIP}:${config.webSocketServerPort}/?role=controlpanel`);

    ws.onmessage = (event) => {
        // const data = JSON.parse(event.data);
        // handleMessage(data);
        const rawData = event.data;
        append(rawData);

        try {
            const data = JSON.parse(rawData);
            handleMessage(data);
        } catch (e) {
            console.error("JSON解析失败", e);
        }
    };

    ws.onopen = () => append("Connected to WebSocket!");
    ws.onclose = () => append("Connection closed");
    ws.onerror = () => append("Error happens");
};

// 消息处理
const handleMessage = (data) => {
    switch (data.command) {
        case "update_single_client_info":
            updateClient(data.command_params);
            break;
        case "update_single_server_info":
            updateServer(data.command_params);
            break;
        case "client_offline":
            removeClient(data.command_params.clientID);
            break;
        case "update_all_info":
            handleFullUpdate(data.command_params);
            break;
    }
};

// 更新客户端列表
const updateClient = (params) => {
    const index = clients.value.findIndex(
        (c) => c.clientID === params.clientID
    );
    if (index > -1) {
        clients.value[index] = { ...clients.value[index], ...params };
    } else {
        clients.value.push(params);
    }
};

const removeClient = (clientID) => {
    clients.value = clients.value.filter((c) => c.clientID !== clientID);
};

// 更新服务器列表
const updateServer = (params) => {
    const index = servers.value.findIndex((s) => s.roomID === params.roomID);
    if (index > -1) {
        servers.value[index] = { ...servers.value[index], ...params };
    } else {
        servers.value.push(params);
    }
};

// 处理全量更新
const handleFullUpdate = (params) => {
    servers.value = params.servers.map((s) => ({
        roomID: s[0],
        ...s[1],
    }));

    clients.value = params.clients.map((c) => ({
        clientID: c[0],
        progress: c[1].progress ?? 0,
        ...c[1],
    }));

    if (servers.value.length > 0) {
        selectRoom(servers.value[0].roomID);
    }
};

// 其他方法
const append = (text) => events.value.push(text);
const clearInfo = () => (events.value = []);
const startServerGame = (gameID) => sendCommand({type:"os"},"start_gameserver", { gameID });
const selectRoom = (roomID) => (selectedRoomID.value = roomID);

// 关闭房间
const closeRoom = (roomID) => {
    sendCommand({type:"os"},"stop_gameserver",{roomID});
    servers.value = servers.value.filter((s) => s.roomID !== roomID);
};

// 开始游戏
const startGame = (roomID)=>{
  sendCommand(
    {type:"gameserver",roomID},
    "start_game",
    {});
}

// 加入房间
const joinRoom = (clientID) => {
    if (!selectedRoomID.value) return;

    const server = servers.value.find((s) => s.roomID === selectedRoomID.value);
    sendCommand(
        {
            type:"gameclient",
            clientID
        },
        "connect_to_server",
        {
            roomID: selectedRoomID.value,
            gameID: server.gameID,
            serverPort: server.serverPort,
        },        
        clientID
    );
};

// 提交玩家姓名
const handleLabelSubmit = (label, clientID) => {
    sendCommand({type:"gameclient",clientID}, "set_client_label", { clientLabel:label });
};

// 退出游戏
const clientQuitGame = (clientID) =>
    sendCommand({type:"gameclient",clientID},"quit_gameclient");

// 新建游戏
const createNewGame = () => {
    console.log("新建游戏按钮被点击");
    // 这里可以添加新建游戏的逻辑
    // 例如：打开新建游戏对话框、跳转到新建游戏页面等
    alert("新建游戏功能待实现");
};

/**
 * 
 * @param target 对象类型, {type:"os"|"gameserver"|"gameclient", [roomID]|[clientID]}
 * @param command  命令
 * @param params 命令参数
 * @param clientID 
 * @param roomID 
 */
const sendCommand = (target, command, params={}) => {
    const message = {
        message_type: "command",
        target,
        command,
        command_params: params,
    };

    ws.send(JSON.stringify(message));
};

onMounted(() => {
    setupWebSocket();
    loadGames();
});
onBeforeUnmount(() => ws?.close());
</script>

<style scoped>
.control-panel {
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
    min-height: 100vh;
    color: #ffffff;
    font-family: 'Microsoft YaHei', sans-serif;
}

.header {
    background: #252839;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.logo {
    display: flex;
    align-items: center;
    gap: 15px;
}

.vr-icon {
    width: 322px;
    height: 67px;
}

.title {
    font-size: 20px;
    font-weight: 600;
    color: #00d4ff;
}

.main-content {
    display: flex;
    height: calc(100vh - 70px);
    padding:5px 0px 0px 0px;
    gap: 5px;
    min-height: 600px;
}

.auto-flex-container {
  display: flex;
  flex: 1; /* 占据剩余空间 */
  min-width: 800px; /* 400px × 2 */
  gap: 5px; /* 内部间隙 */
}

.left-panel {
    width: 200px;
    min-width: 180px;
    background: #252839;
    border-radius: 8px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    position: relative;
    flex-shrink:0;
}

.center-panel,.right-panel {
    flex: 1;
    min-width: 400px;
    background: #252839;
    border-radius: 8px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    overflow-y: auto;
}

.right-panel{
    padding-right:0;
}


.panel-header {
    background: #252839;
    color: #fff;
    padding: 15px 20px;
    font-weight: 600;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 8px 8px 0 0;
    display: flex;
    align-items: center;
    gap: 8px;
}

.title-line {
    width: 4px;
    height: 16px;
    object-fit: contain;
}

.game-list {
    padding: 20px;
}

/* 新建游戏按钮样式 */
.new-game-button {
    width: 80%;
    padding: 12px 15px;
    margin: 0 auto 20px auto;
    background: rgba(0, 255, 127, 0.1);
    border-radius: 6px;
    color: #00ff7f;
    cursor: pointer;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    font-size: 12px;
    font-weight: 600;
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
}

.new-game-button:hover {
    background: rgba(0, 255, 127, 0.2);
    border-color: #00ff7f;
    transform: translateX(-50%) translateY(-1px);
    box-shadow: 0 4px 12px rgba(0, 255, 127, 0.2);
}

.plus-icon {
    font-size: 16px;
    font-weight: bold;
    color: #00ff7f;
}

.layout-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, 200px);
    gap: 10px;
    padding: 10px 5px 0 5px;
}


.footer {
    background: rgba(0, 0, 0, 0.3);
    padding: 15px 30px;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.clear-btn {
    background: linear-gradient(135deg, #ff6b6b, #ee5a52);
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
    transition: all 0.3s ease;
}

.clear-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 8px rgba(255, 107, 107, 0.3);
}

.events-log {
    flex: 1;
    margin-left: 20px;
    max-height: 60px;
    overflow-y: auto;
}

.event-item {
    color: rgba(255, 255, 255, 0.6);
    font-size: 11px;
    margin-bottom: 2px;
    font-family: 'Consolas', monospace;
}

/* 响应式设计 */
@media (max-width: 1400px) {
    .right-panel {
        width: 500px;
        min-width: 350px;
    }
    
    .device-grid {
        grid-template-columns: repeat(3, 1fr);
    }
}

@media (max-width: 1200px) {
    .main-content {
        flex-direction: column;
        height: auto;
        min-height: calc(100vh);
    }
    
    .left-panel {
        width: 100%;
        min-width: auto;
        order: 1;
    }
    
    .center-panel {
        width: 100%;
        min-width: auto;
        order: 2;
        min-height: 400px;
    }
    
    .right-panel {
        width: 100%;
        min-width: auto;
        order: 3;
        min-height: 400px;
    }
    
    .game-list {
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
        padding: 15px;
    }
}

@media (max-width: 768px) {
    .main-content {
        padding: 10px;
        gap: 10px;
    }
    
    
    .title {
        font-size: 16px;
    }
    
    .room-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 15px;
        padding: 15px;
    }
    
    .device-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
        padding: 15px;
    }
    
    .panel-header {
        padding: 12px 15px;
        font-size: 14px;
    }
}

@media (max-width: 480px) {
    .main-content {
        padding: 5px;
        gap: 5px;
    }
    
    
    .title {
        font-size: 14px;
    }
    
    .vr-icon {
        width: 24px;
        height: 24px;
    }
    
    .room-grid {
        grid-template-columns: 1fr;
        gap: 10px;
        padding: 10px;
    }
    
    .device-grid {
        grid-template-columns: 1fr;
        gap: 8px;
        padding: 10px;
    }
    
    .panel-header {
        padding: 10px 12px;
        font-size: 13px;
    }
    
    .game-list {
        padding: 10px;
    }
}
</style>
