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

            <div class="colorwarp">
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

            <div class="settings">
                <p>设置画笔大小</p>
                <input
                    type="range"
                    v-model="lineSize"
                    @input="handleSliderChange"
                    min="1"
                    max="10" />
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

// 画笔相关配置
const selectColor = ref("black");
const lineColor = ref("#1A1A1A");
const lineSize = ref(5);
const bgColor = ref("#fff");
const bgImg = ref("http://maomao.judianseo.com/ceshi.png");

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

// 初始化画布内容
const initCanvas = () => {
    if (!ctx) return;

    // 清空画布
    ctx.clearRect(0, 0, canvasWidth.value, canvasHeight.value);

    // 设置背景色
    ctx.setFillStyle = bgColor.value;
    ctx.fillRect(0, 0, canvasWidth.value, canvasHeight.value);
    ctx.fill();

    // 绘制背景图片
    const image = new Image();
    image.crossOrigin = "anonymous"; // 解决跨域问题
    image.onload = () => {
        ctx.drawImage(image, 0, 0, canvasWidth.value, canvasHeight.value);
    };
    image.src = bgImg.value;
};

// 鼠标按下事件
const handleMouseDown = (e) => {
    if (!ctx) return;

    isDrawing.value = true;
    const rect = canvasRef.value.getBoundingClientRect();
    startX.value = e.clientX - rect.left;
    startY.value = e.clientY - rect.top;

    // 设置画笔参数
    ctx.strokeStyle = lineColor.value;
    ctx.lineWidth = lineSize.value;
    ctx.lineCap = "round";
    ctx.beginPath();
    ctx.moveTo(startX.value, startY.value);
};

// 鼠标移动事件
const handleMouseMove = (e) => {
    if (!ctx || !isDrawing.value) return;

    const rect = canvasRef.value.getBoundingClientRect();
    const temX = e.clientX - rect.left;
    const temY = e.clientY - rect.top;

    // 绘制线条
    ctx.lineTo(temX, temY);
    ctx.stroke();

    // 更新起点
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

// 调整画笔大小
const handleSliderChange = (e) => {
    lineSize.value = parseInt(e.target.value);
};

// 重写
const retDraw = () => {
    initCanvas();
};

// 选择颜色
const selectColorEvent = (str, color) => {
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

// 预览图片
const previewCanvasImg = () => {
    const dataURL = canvasRef.value.toDataURL("image/png");
    const newWindow = window.open();
    newWindow.document.write(
        `<img src="${dataURL}" alt="手写预览" style="max-width:100%; max-height:100vh;">`
    );
};

// 保存画布为图片
const saveCanvasToImage = () => {
    const dataURL = canvasRef.value.toDataURL("image/png");
    const link = document.createElement("a");
    link.download = "handwriting.png";
    link.href = dataURL;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);

    // 显示提示
    alert("图片已保存");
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
}

.handWriting {
    background: #fff;
    width: 100%;
    cursor: crosshair;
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
        min-width: 100px;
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
