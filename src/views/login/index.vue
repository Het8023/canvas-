<template>
    <div class="container">
        <div class="wrapper">
            <div class="handCenter">
                <canvas
                    class="handWriting"
                    :style="{ height: '500px' }"
                    @mousedown="handleMouseDown"
                    @mousemove="handleMouseMove"
                    @mouseup="handleMouseUp"
                    @mouseleave="handleMouseLeave"
                    ref="canvasRef"
                    id="handWriting"></canvas>
            </div>

            <!-- 模式切换 -->
            <div class="mode-switch">
                <button @click="isEraser = false" :class="{ active: !isEraser }">画笔模式</button>
                <button @click="isEraser = true" :class="[isEraser ? 'active' : '', 'eraser-btn']">
                    橡皮擦模式
                </button>
            </div>

            <!-- 底图透明设置按钮 -->
            <div class="bg-switch">
                <button @click="toggleTransparentBg" :class="{ active: isTransparentBg }">
                    {{ isTransparentBg ? "当前：透明底图" : "设置透明底图" }}
                </button>
            </div>

            <!-- 颜色选择器（仅在画笔模式显示） -->
            <div class="colorwarp" v-if="!isEraser">
                <div
                    @click="selectColorEvent('black', '#1A1A1A')"
                    :class="[selectColor === 'black' ? 'color_select' : '', 'color-btn']">
                    黑色
                </div>
                <div
                    @click="selectColorEvent('red', '#ca262a')"
                    :class="[selectColor === 'red' ? 'color_select' : '', 'color-btn']">
                    红色
                </div>
            </div>

            <!-- 画笔/橡皮擦大小设置 -->
            <div class="settings">
                <p>{{ isEraser ? "设置橡皮擦大小" : "设置画笔大小" }}</p>
                <input
                    type="range"
                    v-model="lineSize"
                    @input="handleSliderChange"
                    min="1"
                    max="20" />
                <span class="size-value">{{ lineSize }}</span>
            </div>

            <div class="button-group">
                <button @click="retDraw">重写</button>
                <button @click="saveCanvasAsImg">保存</button>
                <button @click="previewCanvasImg">预览</button>
                <button @click="subCanvas">完成</button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from "vue";

// 画布相关引用和变量
const canvasRef = ref(null);
let ctx = null;
let isDrawing = ref(false);
let startX = ref(null);
let startY = ref(null);
let canvasWidth = ref(0);
let canvasHeight = ref(0);

// 画笔与橡皮擦相关配置
const selectColor = ref("black");
const lineColor = ref("#1A1A1A");
const lineSize = ref(5);
const bgColor = ref("#fff");
const bgImg = ref("http://maomao.judianseo.com/ceshi.png");
const isEraser = ref(false); // 橡皮擦模式开关
const isTransparentBg = ref(false); // 透明底图开关

// 初始化画布
onMounted(() => {
    nextTick(() => {
        const canvas = canvasRef.value;
        if (canvas) {
            ctx = canvas.getContext("2d");

            // 获取容器尺寸并设置canvas尺寸
            const container = canvas.parentElement;
            canvasWidth.value = container.clientWidth;
            canvasHeight.value = container.clientHeight;

            // 设置canvas实际尺寸（解决模糊问题）
            canvas.width = canvasWidth.value;
            canvas.height = canvasHeight.value;

            // 初始化画布
            initCanvas();
        }
    });
});

// 初始化画布内容（根据透明底图状态动态调整）
const initCanvas = () => {
    if (!ctx) return;

    // 清空画布（无论哪种模式都先清除现有内容）
    ctx.clearRect(0, 0, canvasWidth.value, canvasHeight.value);

    if (!isTransparentBg.value) {
        // 非透明模式：绘制背景色和背景图
        ctx.fillStyle = bgColor.value;
        ctx.fillRect(0, 0, canvasWidth.value, canvasHeight.value);

        // 绘制背景图片
        const image = new Image();
        image.crossOrigin = "anonymous"; // 解决跨域问题
        image.onload = () => {
            ctx.drawImage(image, 0, 0, canvasWidth.value, canvasHeight.value);
        };
        image.src = bgImg.value;
    } else {
        // 透明模式：不绘制背景色和背景图，保持画布透明
    }
};

// 切换透明底图状态
const toggleTransparentBg = () => {
    isTransparentBg.value = !isTransparentBg.value;
    initCanvas(); // 重新初始化画布应用新状态
};

// 鼠标按下事件
const handleMouseDown = (e) => {
    if (!ctx) return;

    isDrawing.value = true;
    const rect = canvasRef.value.getBoundingClientRect();
    startX.value = e.clientX - rect.left;
    startY.value = e.clientY - rect.top;

    // 设置画笔/橡皮擦参数
    ctx.lineWidth = lineSize.value;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";

    if (isEraser.value) {
        // 橡皮擦模式
        ctx.globalCompositeOperation = "destination-out";
        ctx.strokeStyle = "rgba(0,0,0,1)";
    } else {
        // 画笔模式
        ctx.globalCompositeOperation = "source-over";
        ctx.strokeStyle = lineColor.value;
    }

    ctx.beginPath();
    ctx.moveTo(startX.value, startY.value);
};

// 鼠标移动事件
const handleMouseMove = (e) => {
    if (!ctx || !isDrawing.value) return;

    const rect = canvasRef.value.getBoundingClientRect();
    const temX = e.clientX - rect.left;
    const temY = e.clientY - rect.top;

    ctx.lineTo(temX, temY);
    ctx.stroke();

    startX.value = temX;
    startY.value = temY;
};

// 鼠标抬起事件
const handleMouseUp = () => {
    isDrawing.value = false;
};

// 鼠标离开事件
const handleMouseLeave = () => {
    isDrawing.value = false;
};

// 调整画笔/橡皮擦大小
const handleSliderChange = (e) => {
    lineSize.value = parseInt(e.target.value);
};

// 重写
const retDraw = () => {
    initCanvas();
};

// 选择颜色（自动切换到画笔模式）
const selectColorEvent = (str, color) => {
    isEraser.value = false;
    selectColor.value = str;
    lineColor.value = color;
};

// 完成并保存
const subCanvas = () => {
    saveCanvasToImage();
};

// 保存到本地
const saveCanvasAsImg = () => {
    saveCanvasToImage();
};

// 预览图片（预览时也添加黑色底色，与保存效果一致）
const previewCanvasImg = () => {
    const dataURL = getCanvasWithBlackBg();
    const newWindow = window.open();
    newWindow.document.write(
        `<img src="${dataURL}" alt="手写预览" style="max-width:100%; max-height:100vh; background:#fff;">`
    );
};

// 核心函数：生成带黑色底色的canvas数据（最下层为纯黑，上层叠加原画布内容）
const getCanvasWithBlackBg = () => {
    const originalCanvas = canvasRef.value;
    if (!originalCanvas) return "";

    // 1. 创建临时canvas（与原canvas尺寸一致，仅用于生成图片）
    const tempCanvas = document.createElement("canvas");
    tempCanvas.width = originalCanvas.width;
    tempCanvas.height = originalCanvas.height;
    const tempCtx = tempCanvas.getContext("2d");

    // 2. 第一步：绘制纯黑色作为最底层底色
    tempCtx.fillStyle = "#000"; // 纯黑色
    tempCtx.fillRect(0, 0, tempCanvas.width, tempCanvas.height);

    // 3. 第二步：将原canvas的所有内容（笔迹、背景图/透明背景）叠加在黑色底色之上
    tempCtx.drawImage(originalCanvas, 0, 0);

    // 4. 导出为PNG图片数据
    return tempCanvas.toDataURL("image/png");
};

// 保存画布为图片（使用带黑色底色的canvas数据）
const saveCanvasToImage = () => {
    const dataURL = getCanvasWithBlackBg();
    const link = document.createElement("a");
    link.download = "handwriting_with_black_bg.png"; // 文件名提示带黑色底色
    link.href = dataURL;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);

    alert("图片已保存（最下层已添加纯黑底色）");
};
</script>

<style lang="scss" scoped>
.container {
    padding: 20px;
    background: #fbfbfb;
    min-height: 100vh;
    box-sizing: border-box;
}

.wrapper {
    max-width: 1000px;
    margin: 0 auto;
    font-size: 16px;
}

.handCenter {
    border: 2px dashed #e9e9e9;
    overflow: hidden;
    box-sizing: border-box;
    margin-bottom: 20px;
    /* 透明底图时添加浅色背景方便绘制，不影响保存效果 */
}

.handWriting {
    background: transparent; /* 画布本身透明，通过父容器显示辅助背景 */
    width: 100%;
    cursor: crosshair;
}

// 模式切换按钮样式
.mode-switch {
    display: flex;
    gap: 10px;
    margin-bottom: 15px;

    button {
        padding: 8px 16px;
        border: 1px solid #008ef6;
        background: transparent;
        color: #008ef6;
        cursor: pointer;
        border-radius: 4px;
        transition: all 0.2s;

        &.active {
            background: #008ef6;
            color: white;
        }

        &:hover {
            opacity: 0.9;
        }
    }
}

// 底图透明切换按钮样式
.bg-switch {
    margin-bottom: 20px;

    button {
        padding: 8px 16px;
        border: 1px solid #666;
        background: transparent;
        color: #666;
        cursor: pointer;
        border-radius: 4px;
        transition: all 0.2s;

        &.active {
            border-color: #ff6b35;
            background: #ff6b35;
            color: white;
        }

        &:hover {
            opacity: 0.9;
        }
    }
}

.colorwarp {
    display: flex;
    gap: 15px;
    margin-bottom: 20px;
    align-items: center;
}

.color-btn {
    width: 40px;
    height: 40px;
    cursor: pointer;
    transition: transform 0.2s;
}

.color-btn:hover {
    transform: scale(1.1);
}

.color_select {
    border: 2px solid #008ef6;
    border-radius: 50%;
}

.settings {
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    gap: 10px;

    p {
        margin: 0;
        min-width: 120px;
    }

    input[type="range"] {
        flex-grow: 1;
        max-width: 300px;
    }

    .size-value {
        min-width: 30px;
        text-align: center;
    }
}

.button-group {
    display: flex;
    gap: 15px;
    justify-content: center;

    button {
        padding: 10px 20px;
        background-color: #008ef6;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        font-size: 14px;
        transition: background-color 0.2s;

        &:hover {
            background-color: #0066b3;
        }
    }
}
</style>
