```js
const fs = require('fs');

const filePath = '/path/to/output_file.json'; // 替换为实际的JSON文件路径

// 读取JSON文件
fs.readFile(filePath, 'utf8', (err, data) => {
  if (err) {
    console.error('读取文件时发生错误:', err);
    return;
  }

  try {
    const jsonData = JSON.parse(data);
    console.log('成功读取JSON数据:', jsonData);
    // 在这里你可以对jsonData进行进一步处理
  } catch (error) {
    console.error('解析JSON时发生错误:', error);
  }
});

```