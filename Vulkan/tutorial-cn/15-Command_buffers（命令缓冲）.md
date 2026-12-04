# 15 命令缓冲（Command buffers）

> 原文：https://vulkan-tutorial.com/Drawing_a_triangle/Drawing/Command_buffers

- 命令池
- 命令缓冲分配
- 命令缓冲录制
- 开始渲染通道
- 基本绘制命令
- 收尾

Vulkan 里的命令，比如绘制操作和内存传输，不是通过函数调用直接执行的。你必须把想执行的所有操作**录制**到命令缓冲对象里。好处是：等你准备好告诉 Vulkan 要做什么时，所有命令一次性提交，Vulkan 能更高效地处理——因为全部命令都在手上。此外，需要的话命令录制还可以在多个线程里进行。

## 命令池（Command pools）

创建命令缓冲之前必须先创建命令池。命令池管理用来存放缓冲的内存，命令缓冲从池里分配。加一个新的类成员存 `VkCommandPool`：

```cpp
VkCommandPool commandPool;
```

然后新建 `createCommandPool` 函数，在 `initVulkan` 里帧缓冲创建完之后调用。

```cpp
void initVulkan() {
    createInstance();
    setupDebugMessenger();
    createSurface();
    pickPhysicalDevice();
    createLogicalDevice();
    createSwapChain();
    createImageViews();
    createRenderPass();
    createGraphicsPipeline();
    createFramebuffers();
    createCommandPool();
}

...

void createCommandPool() {

}
```

命令池的创建只有两个参数：

```cpp
QueueFamilyIndices queueFamilyIndices = findQueueFamilies(physicalDevice);

VkCommandPoolCreateInfo poolInfo{};
poolInfo.sType = VK_STRUCTURE_TYPE_COMMAND_POOL_CREATE_INFO;
poolInfo.flags = VK_COMMAND_POOL_CREATE_RESET_COMMAND_BUFFER_BIT;
poolInfo.queueFamilyIndex = queueFamilyIndices.graphicsFamily.value();
```

命令池有两个可用的标志：

- `VK_COMMAND_POOL_CREATE_TRANSIENT_BIT`：提示命令缓冲会经常用新命令重新录制（可能改变内存分配行为）
- `VK_COMMAND_POOL_CREATE_RESET_COMMAND_BUFFER_BIT`：允许命令缓冲**单独**重新录制；没有这个标志，它们只能一起重置

我们每帧都要录制命令缓冲，所以希望能重置它并在上面重新录制。因此需要给命令池设置 `VK_COMMAND_POOL_CREATE_RESET_COMMAND_BUFFER_BIT` 标志位。

命令缓冲通过提交到设备队列上来执行——就是我们之前取回的图形队列和呈现队列。**每个命令池只能分配提交到单一类型队列上的命令缓冲**。我们要录制的是绘制命令，所以选了图形队列族。

```cpp
if (vkCreateCommandPool(device, &poolInfo, nullptr, &commandPool) != VK_SUCCESS) {
    throw std::runtime_error("failed to create command pool!");
}
```

用 `vkCreateCommandPool` 完成命令池的创建，没有什么特别的参数。命令在整个程序运行期间都要用来往屏幕上画东西，所以池只在程序结束时销毁：

```cpp
void cleanup() {
    vkDestroyCommandPool(device, commandPool, nullptr);

    ...
}
```

## 命令缓冲分配（Command buffer allocation）

现在可以开始分配命令缓冲了。

加一个 `VkCommandBuffer` 对象作类成员。命令缓冲在它的命令池销毁时会自动释放，所以不需要显式清理。

```cpp
VkCommandBuffer commandBuffer;
```

现在写 `createCommandBuffer` 函数，从命令池里分配一个命令缓冲。

```cpp
void initVulkan() {
    createInstance();
    setupDebugMessenger();
    createSurface();
    pickPhysicalDevice();
    createLogicalDevice();
    createSwapChain();
    createImageViews();
    createRenderPass();
    createGraphicsPipeline();
    createFramebuffers();
    createCommandPool();
    createCommandBuffer();
}

...

void createCommandBuffer() {

}
```

命令缓冲用 `vkAllocateCommandBuffers` 函数分配，它接收一个 `VkCommandBufferAllocateInfo` 结构作参数，指定命令池和要分配的缓冲数量：

```cpp
VkCommandBufferAllocateInfo allocInfo{};
allocInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_ALLOCATE_INFO;
allocInfo.commandPool = commandPool;
allocInfo.level = VK_COMMAND_BUFFER_LEVEL_PRIMARY;
allocInfo.commandBufferCount = 1;

if (vkAllocateCommandBuffers(device, &allocInfo, &commandBuffer) != VK_SUCCESS) {
    throw std::runtime_error("failed to allocate command buffers!");
}
```

`level` 参数指定分配的命令缓冲是一级（primary）还是二级（secondary）：

- `VK_COMMAND_BUFFER_LEVEL_PRIMARY`：可以提交到队列执行，但不能被其他命令缓冲调用。
- `VK_COMMAND_BUFFER_LEVEL_SECONDARY`：不能直接提交，但可以被一级命令缓冲调用。

我们这里不会用到二级命令缓冲，但可以想象：它对复用一级命令缓冲里的通用操作很有用。

因为只分配一个命令缓冲，`commandBufferCount` 参数就是 1。

## 命令缓冲录制（Command buffer recording）

现在写 `recordCommandBuffer` 函数，把想执行的命令写进命令缓冲。要用的 `VkCommandBuffer` 作为参数传入，同时传入的还有我们要写入的当前交换链图像的索引。

```cpp
void recordCommandBuffer(VkCommandBuffer commandBuffer, uint32_t imageIndex) {

}
```

录制命令缓冲总是从调用 `vkBeginCommandBuffer` 开始，参数是一个小的 `VkCommandBufferBeginInfo` 结构，指定这个命令缓冲的用法细节。

```cpp
VkCommandBufferBeginInfo beginInfo{};
beginInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_BEGIN_INFO;
beginInfo.flags = 0; // Optional
beginInfo.pInheritanceInfo = nullptr; // Optional

if (vkBeginCommandBuffer(commandBuffer, &beginInfo) != VK_SUCCESS) {
    throw std::runtime_error("failed to begin recording command buffer!");
}
```

`flags` 参数指定我们打算怎么使用这个命令缓冲，可用的值有：

- `VK_COMMAND_BUFFER_USAGE_ONE_TIME_SUBMIT_BIT`：命令缓冲执行一次后会立即重新录制。
- `VK_COMMAND_BUFFER_USAGE_RENDER_PASS_CONTINUE_BIT`：这是一个完全在单个渲染通道内部的二级命令缓冲。
- `VK_COMMAND_BUFFER_USAGE_SIMULTANEOUS_USE_BIT`：命令缓冲可以在已经处于待执行状态的同时重新提交。

这些标志现在都不适用于我们。

`pInheritanceInfo` 参数只对二级命令缓冲有意义，它指定从调用它的一级命令缓冲继承哪些状态。

如果命令缓冲已经录制过一次，再调用 `vkBeginCommandBuffer` 会**隐式重置**它。不能在以后往缓冲里追加命令。

## 开始渲染通道（Starting a render pass）

绘制从用 `vkCmdBeginRenderPass` 开始渲染通道起步。渲染通道通过 `VkRenderPassBeginInfo` 结构里的一些参数来配置。

```cpp
VkRenderPassBeginInfo renderPassInfo{};
renderPassInfo.sType = VK_STRUCTURE_TYPE_RENDER_PASS_BEGIN_INFO;
renderPassInfo.renderPass = renderPass;
renderPassInfo.framebuffer = swapChainFramebuffers[imageIndex];
```

前几个参数是渲染通道本身和要绑定的附件。我们为每张交换链图像都创建了一个帧缓冲，它被指定为颜色附件。因此需要绑定我们要绘制的那张交换链图像对应的帧缓冲。用传入的 `imageIndex` 参数，就能为当前交换链图像挑出正确的帧缓冲。

```cpp
renderPassInfo.renderArea.offset = {0, 0};
renderPassInfo.renderArea.extent = swapChainExtent;
```

接下来两个参数定义渲染区域的尺寸。渲染区域定义着色器的加载和存储发生在哪里。这个区域之外的像素值是未定义的。它应该与附件的尺寸一致以获得最佳性能。

```cpp
VkClearValue clearColor = {{{0.0f, 0.0f, 0.0f, 1.0f}}};
renderPassInfo.clearValueCount = 1;
renderPassInfo.pClearValues = &clearColor;
```

最后两个参数定义 `VK_ATTACHMENT_LOAD_OP_CLEAR` 使用的清除值——我们把它用作颜色附件的加载操作。我把清除色定义成 100% 不透明的黑色。

```cpp
vkCmdBeginRenderPass(commandBuffer, &renderPassInfo, VK_SUBPASS_CONTENTS_INLINE);
```

渲染通道现在可以开始了。所有录制命令的函数都可以通过 `vkCmd` 前缀认出来。它们**全部返回 `void`**，所以录制结束之前不会有错误处理。

每个命令的第一个参数总是要录制命令进去的命令缓冲。第二个参数是我们刚提供的渲染通道的细节。最后一个参数控制渲染通道内的绘制命令如何提供，它有两个可能的值：

- `VK_SUBPASS_CONTENTS_INLINE`：渲染通道命令将嵌入在一级命令缓冲自身里面，不执行任何二级命令缓冲。
- `VK_SUBPASS_CONTENTS_SECONDARY_COMMAND_BUFFERS`：渲染通道命令将从二级命令缓冲里执行。

我们不用二级命令缓冲，所以选第一个。

## 基本绘制命令（Basic drawing commands）

现在可以绑定图形管线了：

```cpp
vkCmdBindPipeline(commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, graphicsPipeline);
```

第二个参数指定管线对象是图形管线还是计算管线。现在我们已经告诉 Vulkan 在图形管线里执行哪些操作、在片元着色器里使用哪个附件。

正如固定功能那一章提到的，我们把这条管线的视口和裁剪矩形状态指定成了**动态**的。所以需要在发出绘制命令之前，在命令缓冲里设置它们：

```cpp
VkViewport viewport{};
viewport.x = 0.0f;
viewport.y = 0.0f;
viewport.width = static_cast<float>(swapChainExtent.width);
viewport.height = static_cast<float>(swapChainExtent.height);
viewport.minDepth = 0.0f;
viewport.maxDepth = 1.0f;
vkCmdSetViewport(commandBuffer, 0, 1, &viewport);

VkRect2D scissor{};
scissor.offset = {0, 0};
scissor.extent = swapChainExtent;
vkCmdSetScissor(commandBuffer, 0, 1, &scissor);
```

现在可以发出三角形的绘制命令了：

```cpp
vkCmdDraw(commandBuffer, 3, 1, 0, 0);
```

`vkCmdDraw` 函数本身有点平淡无奇，但它这么简单正是因为我们提前指定了所有信息。除了命令缓冲，它有以下几个参数：

- `vertexCount`：虽然我们没有顶点缓冲，但严格来说仍然有 3 个顶点要画。
- `instanceCount`：用于实例化渲染，不做实例化就用 `1`。
- `firstVertex`：用作顶点缓冲的偏移，定义 `gl_VertexIndex` 的最小值。
- `firstInstance`：用作实例化渲染的偏移，定义 `gl_InstanceIndex` 的最小值。

## 收尾（Finishing up）

渲染通道现在可以结束了：

```cpp
vkCmdEndRenderPass(commandBuffer);
```

命令缓冲的录制也完成了：

```cpp
if (vkEndCommandBuffer(commandBuffer) != VK_SUCCESS) {
    throw std::runtime_error("failed to record command buffer!");
}
```

下一章我们写主循环的代码：从交换链取一张图像，录制并执行命令缓冲，然后把完成的图像还给交换链。
