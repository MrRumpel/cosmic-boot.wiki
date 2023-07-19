```js
const fs = require('fs');
const readline = require('readline');

const filePath = '/path/to/output_file.json'; // 替换为实际的 JSON 文件路径

// 创建读取流
const readStream = fs.createReadStream(filePath, 'utf8');

// 创建逐行读取的接口
const rl = readline.createInterface({
  input: readStream,
  crlfDelay: Infinity // 用于保留 Windows 平台的换行符
});

// 逐行读取并处理 JSON 数据
rl.on('line', (line) => {
  try {
    const jsonData = JSON.parse(line);
    console.log('成功读取JSON数据:', jsonData);
    // 在这里你可以对 jsonData 进行进一步处理
  } catch (error) {
    console.error('解析JSON时发生错误:', error);
  }
});

// 当读取完成时触发
rl.on('close', () => {
  console.log('读取完成');
});

```