# 1、目录结构
`filesystem` 存放文件系统相关的源码

`freetype` 字体引擎（当前阶段未使用）

`hal` 使用c++封装的硬件抽象层（当前阶段未使用）

`hardware` 底层硬件驱动，使用c语言编写

`hardware\include` 底层硬件驱动的头文件，操作硬件时使用到的接口存放在这里

`include` 软件实现部分（控制台、延迟程序等）的头文件

`script` 链接、编译脚本

固件启动的主入口在boot.c的boot函数中，经过一系列初始化后调用main.cpp的main主函数。

# 2、硬件接口函数
> ##  1、串口调试类 `uart_debug.h`
> > boot初始化之后当前串口通信的波特率为921600 bps
> > 用法同printf
> > ```c
> > uartdbg_printf(uint8_t *p, ... );
> > ``` 
> >  用法同putc
> > ```c
> > uartdbg_putc(uint8_t c);
> > ```
> > 串口输出当前arm处理器中寄存器的数值
> > ```c
> > uartdbg_print_regs(void)
> > ```

> ## 2、屏幕显示类 `display.h`
> > 屏幕初始化，在开始使用屏幕的时候先进行初始化操作，调用一次即可。
> > ```c
> > void LCD_init(void)
> > ```
> > 通过8080总线向LCD发送命令(DMA方式)，命令值可参考屏幕的资料，cmd：命令值   cmd_size：命令长度（1\~4字节）
> > ```c
> > void LCD_write_cmd(unsigned int cmd, unsigned int cmd_size); 
> > ```
> > 通过8080总线向LCD发送数据(DMA方式)（或者是命令的参数），数据（参数）值可参考屏幕的资料，dat：数据值   dat_size：数据长度（1\~4字节）
> > ```c
> > void LCD_write_cmd(unsigned int dat, unsigned int dat_size); 
> > ```
> > 往显存写入一个像素点，x,y坐标和灰度值0\~255，写入的像素保持在显存中，需要等下次刷新后显示（可设置自动刷新或手动刷新）
> > ```c
> > void LCD_write_pix(unsigned int x,unsigned int y,unsigned char color);
> > ```
> > 清空显存，需要等下次刷新后显示（可设置自动刷新或手动刷新）
> > ```c
> > void LCD_clear_buffer(void);
> > ```
> > 将显存的数据刷新到LCD进行显示（DMA方式）。
> > ```c
> > void LCD_flush_buffer(void);
> > ```
> > 设置LCD的灰度模式，目前可选的有`PIX_FORMAT_GRAY4`四阶灰度和`PIX_FORMAT_GRAY256`256阶灰度
> > ```c
> > void LCD_set_pix_format(lcd_pix_format pix_format);
> > ```
> > 在显存指定坐标处显示一个ASCII字符串，`x,y`坐标，`width`文本区域宽度（像素），`height`文本区域高度（像素），`size`字体大小可选12、16、24号字体，`*p`字符串数据
> > ```c
> > void LCD_show_string(uint16_t x,uint16_t y,uint16_t width,uint16_t height,uint8_t size,uint8_t color,uint8_t *p);
> > ```
> > 调用此函数后将开始通过DMA自动将显存的内容搬运到LCD内部进行显示（使用前先初始化屏幕和中断系统）
> > ```c
> > void LCD_dma_flush_auto_buffer_start(void);
> > ```
> > 停止自动刷屏
> > ```c
> > void LCD_dma_flush_auto_buffer_stop(void);
> > ```
> > 开启垂直方向的循环滚屏功能
> > ```c
> > void LCD_scroll_on();
> > ```
> > 将屏幕向上滚动`pixs`个像素，上方溢出的像素会自动补充到下方。
> > ```c
> > void LCD_scroll_up(unsigned int pixs);
> > ```
> > 将屏幕向下滚动`pixs`个像素，下方溢出的像素会自动补充到上方。
> > ```c
> > void LCD_scroll_down(unsigned int pixs);
> > ```

> ## 3、键盘控制类 `keyboard.h`
> > 键盘的初始化，在开始使用键盘之前先调用，调用一次即可。
> > ```c
> > void keyboard_init();
> > ```
> > 扫描全部按键状态，扫描完成后各个按键的状态会保存到内存中，之后通过`is_key_down()`函数读取某个按键状态。
> > ```c
> > void key_scan();
> > ```
> > 读取某个按键的状态，`key`为键值，可查看'hardware\include\keyboard.h'寻找对应的按键。
> > ```
> > unsigned int is_key_down(keys key);
> > ```

> ## 4、中断系统类 `irq.h`
> > 中断系统的初始化。
> > ```c
> > irq_init(void);
> > ```
> > 安装相应中断号的中断服务函数，`irq_n`为中断号，可在`hardware\include\registers\hw_irq.h`中查找，`service_program`指向服务函数的指针
> > ```c
> > irq_install_service(unsigned int irq_n,unsigned int *service_program);
> > ```
> > 设置对应中断号的开关，`irq_n`为中断号，`enable`是否允许中断。注：在打开对应的中断开关前应先安装好中断服务函数
> > ```c
> > irq_set_enable(unsigned int irq_n, unsigned int enable);
> > ```
> > 允许CPU响应中断。
> > ```c
> > void enable_interrupts();
> > ```
> > 禁止CPU响应中断。
> > ```c
> > void disable_interrupts();
> > ```

> ## 5、内存管理类 `mmu.h`
> > 一级页表的初始化，内存的段、页映射，缓存开关之类等等参数可以按自己喜好到这个函数内部设定。
> > ```c
> > void DFLTP_init(void);
> > ```
> > 各个工作模式下栈的初始化，目前将5个工作模式的栈设置在内存的尾端，可自行到改函数内按喜好修改地址。
> > ```c
> > void stack_init(void);
> > ```
> > 模式切换，可将CPU切换到`USER_MODE`、`FIQ_MODE`、`IRQ_MODE`、`SVC_MODE`、`ABT_MODE`、`UND_MODE`、`SYS_MODE`任意一种模式。
> > ```c
> > void switch_mode(int mode);
> > ```
> > 获取当前CPU所在的模式。
> > ```c
> > unsigned int get_mode(void);
> > ```
> > 打开MMU，打开之后将根据映射表进行内存地址的转换，在打开MMU之前应先初始化一级页表。
> > ```c
> > void enable_mmu(void);
> > ```
> > 关闭MMU。
> > ```c
> > void disable_mmu(void);
> > ```

> ## 6、闪存操作类 `nand.h`
> > 初始化Flash，之后便可以进行读写操作，在使用之前应先初始化中断系统。
> > ```c
> > void NAND_init(void);
> > ```
> > 读取Flash中任意一个或连续的多个页（读取硬件Flash的页大小为2KB）
> > 
> > `start_page`为开始读取的页（从零开始）
> > 
> > `pages`为读取的页数
> > 
> > `buffer`读取到的内存地址
> > 
> > `timeout_ms`超时时间，为零默认为10秒。
> > 
> > 读成功返回`operationDone`
> > 
> > 设备正忙无法进行读操作返回`deviceBusy`
> > 
> > 读操作超时返回`deviceTimeout`
> > ```c
> > unsigned int read_nand_pages(unsigned int start_page, unsigned int pages, unsigned int *buffer, unsigned int timeout_ms);
> > ```

> ## 7、定时器类 `timer.h`
> > 使用定时器之前先进行初始化，调用一次即可。
> > ```c
> > void timer_init();
> > ```
> > 设置定时器n的参数，`n`为定时器编号，范围`0\~3`
> > 
> > `isRepeat`超时后是否自动重新开始计时
> > 
> > `accuracy`计时精度，设置计时器内部增加一个tick的时间，可在头文件中查看可选项
> > 
> > `callback`为计数器溢出后立即调用的函数地址
> > ```c
> > char timer_set(char n, char isRepeat, char accuracy, unsigned int *callback);
> > ```
> > 设定计数溢出时的tick数，并立即开始计数。`n`为定时器编号，范围`0\~3`，`count`为计数器溢出值。
> > ```c
> > void timer_start(char n, unsigned short count);
> > ```
> > 停止计时器并清零溢出值，`n`为定时器编号，范围`0\~3`。
> > ```c
> > void timer_stop(char n);
> > ```
> > 计数器tick值复位，需要在callback函数中进行调用以保证能重新开始下一轮计数。
> > ```c
> > void timer_reset(char n);
> > ```
> > 获取计数器当前剩余的计数值，即当前tick数和溢出值的差值。
> > ```
> > unsigned short timer_get(char n);
> > ```

> ## 8、RTC时钟类 `rtc.h`
> > RTC时钟初始化，初始化之后才可读写RTC内部的数据
> > ```c
> > char rtc_init();
> > ```
> > 设置RTC内部毫秒位的数值
> > ```c
> > void rtc_ms_set(unsigned int count);
> > ```
> > 获取RTC内部毫秒位的数值
> > ```c
> > unsigned int rtc_ms_get();
> > ```
> > 重置RTC内部毫秒位的数值
> > ```c
> > void rtc_ms_reset();
> > ```
> > 设置RTC内部秒位的数值
> > ```c
> > char rtc_sec_set(unsigned int count);
> > ```
> > 获取RTC内部秒位的数值
> > ```c
> > unsigned int rtc_sec_get();
> > ```
> > 设置RTC内部额外后备寄存器的值，此类寄存器可供用户或系统使用，内部存储的值在关机状态且供电保持的情况下会一直保存。
> > 
> > `n`指定寄存器号，范围`2\~5`
> > 
> > `general`设定值
> > ```c
> > char rtc_persistent_set(char n, unsigned int general);
> > ```
> > 读取RTC内部额外后备寄存器的值，此类寄存器可供用户或系统使用，内部存储的值在关机状态且供电保持的情况下会一直保存。
> > 
> > `n`指定寄存器号，范围`2\~5`
> > ```c
> > unsigned int rtc_persistent_get(char n);
> > ```

> ## 9、电源控制类
> > 重新启动设备,`option`重启参数，1为完全复位，2为复位芯片上数字逻辑部分，供电系统保持原状态，其他值无作用。
> > '''c
> > void reboot_test(int option);
> > '''
