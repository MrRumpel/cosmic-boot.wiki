```JS
const fs = require('fs');

const filePath = '/path/to/output_file.json'; // 替换为实际的JSON文件路径

const data = [
  { name: 'John', email: 'john@example.com', age: 30 },
  { name: 'Alice', email: 'alice@example.com', age: 25 },
  { name: 'Bob', email: 'bob@example.com', age: 35 }
];

// 创建写入流
const writeStream = fs.createWriteStream(filePath, { flags: 'a', encoding: 'utf8' });

// 逐行将数据写入文件
data.forEach((obj) => {
  const jsonString = JSON.stringify(obj);
  writeStream.write(jsonString + '\n');
});

// 关闭写入流
writeStream.end();

writeStream.on('finish', () => {
  console.log('数据写入完成');
});

writeStream.on('error', (err) => {
  console.error('数据写入失败:', err);
});

```
