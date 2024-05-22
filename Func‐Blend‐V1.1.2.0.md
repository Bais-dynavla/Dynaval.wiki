> **在按键绑定中设置它即可使用**  
> **You can use it by setting it in the key binding**  
> ![](https://github.com/Bais-dynavla/Image/blob/main/blend/bind.png)  


***


> **功能说明**  
> **Function Description**  
> **当你按下绑定按键后，如果你手持的物品，以及瞄准的方块，在颜色库中有颜色，则会将目标方块作为前景色，手持方块作为背景色，进行混合，向左为多模式混合，向右为Alpha混合**  
> **When you press the bound key, if the item you are holding and the block you are aiming at have colors in the color library, the target block will be used as the foreground color and the held block as the background color for blending. To the left is multi-mode blending, to the right is Alpha blending**


***


# **Example**   
> ![](https://github.com/Bais-dynavla/Image/blob/main/blend/exp.gif)


***


# **Alpha**
> 当按下按键后，从开始位置（包括此位置）向右都属于Alpha混合模式  
> After pressing the key, from the starting position (including this position) to the right are all Alpha blending modes  
> ![](https://github.com/Bais-dynavla/Image/blob/main/blend/alpha.png)


***


# **Mode**
> 当按下按键后，从开始位置（不包括此位置）向左都属于多模式混合，排列分别为(从左往右):  
> After pressing the key, from the starting position (excluding this position) to the left are all multi-mode blending, arranged from left to right:  
> 1. 划分_Divide
> 2. 减去_Subtract
> 3. 排除_Exclusion
> 4. 差值_Difference
> 5. 点光_Pin Light
> 6. 线性光_Linear Light
> 7. 亮光_Vivid Light
> 8. 强光_Hard Light
> 9. 柔光_Soft Light
> 10. 叠加_Overlay
> 11. 浅色_Lighter Color
> 12. 线性减淡(添加)_Linear Dodge(Add)
> 13. 颜色减淡_Color Dodge
> 14. 滤色_Screen
> 15. 变亮_Lighten
> 16. 深色_Darker Color
> 17. 线性加深_Linear Burn
> 18. 颜色加深_Color Burn
> 19. 正片叠底_Multiply
> 20. 变暗_Darken  
> ![](https://github.com/Bais-dynavla/Image/blob/main/blend/mode.png)