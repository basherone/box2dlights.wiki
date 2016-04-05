自定义视窗的支持（例如分辨率无关视窗）只在box2dlights 1.3以后可用, 如果您使用的是旧版本，请至少更新到1.3

为了能正确的进行视窗渲染, 如果不使用默认值，您应该手动设置:

`
rayHandler.useCustomViewport(x, y, width, height);
`

其中x, y, width, height是你自定义视窗的值。 窗口大小调整或视窗尺寸变更后为了能正确的渲染，应再次手动调用此方法。 比如在resize(width, height)方法中。

当没有更多的需要时，可以重置为默认设置：

`
rayHandler.useDefaultViewport();
`
