[【中配】快速平方根倒数：雷神之锤3的经典算法解析 - Nemean_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1Fj48zME9t/?spm_id_from=333.1391.0.0&vd_source=ff2685e19b34717c92fdf5dcdc8af220)

对于B站该视频中的部分关键代码解析

![image-20251028203111528](C:\Users\86177\AppData\Roaming\Typora\typora-user-images\image-20251028203111528.png)

该视频最令人难以理解的就是此处的≈符号，许多人没有注意就会产生问题说问什么bit就等于log(itself)了，但其实事实是这里的log(y)=affine(bit)，然后这里约等于相当于隐藏了一个关键信息，只要把约等于用一个确定的映射关系来看待，那么该算法后续步骤就非常好理解了。



对于视频我的部分草稿如下：

i是什么，y是什么

输入的数是y=number
i是number的bit位，一个数的bit就是它的对数，就是这里的

一个数的位i表示是2^23*E+M   表示的数值就是(1+M/2^23)*2*(E-127)->number

log(y)=M/2^23+U+E-127=(i)/(2^23)+$\mu$-127

log(y)=affine(i)   

-0.5affine(i)

