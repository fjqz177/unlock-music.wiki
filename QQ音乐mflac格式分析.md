# QQ音乐mflac格式分析
    最近发现QQ音乐使用了新的加密音乐格式，于是尝试着手分析
## 从文件大小入手
- 分别使用不同的客户端下载了同一首音乐的qmcflac格式和新的mflac格式
- 将qmcflac转换回普通flac格式
1. 对比发现mflac格式文件大小总是比flac大368bytes
2. 使用WinHex查看文件，发现mflac文件末端的368bytes中除了最后3bytes都是可打印字符
    - ![](https://tool.ixarea.com/docs/mflac/1-mflac-end.png)
    - ![](https://tool.ixarea.com/docs/mflac/1-flac-end.png)
3. 明显，此段为base64编码的数据（除去末端364bytes）,初步猜测是加密密钥数据。
最后4Bytes为Little-Endian的364，即前面密钥数据的长度。
并据此猜测，mflac不再和qmcflac一样使用固定mask。
- 由于decode后无法直接得到有意义数据，估计使用了非对称加密。难以找到突破口，于是暂时放弃。

## 参考qmcflac的加密方式
- qmcflac使用一个128bytes的mask（其实可以用64bytes的mask生成）与flac进行xor运算，并每0x8000bytes后mask向后偏移1byte
- 参考破解qmcflac时，选取文件中一长段（根据经验普遍存在）原数据为0x00的区域，从而获得对应mask
    - ![六号flac文件](https://tool.ixarea.com/docs/mflac/2-zero-6-flac.png)
    - ![六号mflac文件](https://tool.ixarea.com/docs/mflac/2-zero-6-mflac.png)
1. 证实mflac不同文件使用不同mask，但mask特征和qmcflac非常类似
    - ![三号mflac文件](https://tool.ixarea.com/docs/mflac/2-zero-3.png)
    - ![四号mflac文件](https://tool.ixarea.com/docs/mflac/2-zero-4.png)
    - ![qmcflac文件](https://tool.ixarea.com/docs/mflac/2-zero-qmcflac.png)
2. 尝试用mflac文件提取出来的mask，根据qmcflac时的方法，解密自身。
    - ![代码](https://tool.ixarea.com/docs/mflac/3-test-code.png)
    - ![源mflac](https://tool.ixarea.com/docs/mflac/3-test-mflac.png)
    - ![输出flac](https://tool.ixarea.com/docs/mflac/3-test-out-flac.png)
    - ![SHA256](https://tool.ixarea.com/docs/mflac/3-test-sha256sum.png)
- **成功解密，但是此方案不确定能对所有文件有效（不能确保所有文件都有一长段0x00的区域）** 因此该方案只能适用于mflac无法使用于mgg

## 尝试实现自动检测和提取mask
![简单验证](https://tool.ixarea.com/docs/mflac/4-verify.png)

## 有空再补充
- 将128bytes的mask转换成64bytes
- 尝试分析其密钥数据
