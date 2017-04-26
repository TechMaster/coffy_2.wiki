Cài đặt 👍 

```
const elas = require( './elastic/index' );
```
- Các function chính 👍 

- Tạo database 
```
elas.createIndex (index, cb);
```
- Xóa database
```
elas.deleteIndex (index, cb);
```
- Thêm document 
```
elas.insertDocument (index, type, doc, cb);
```
- Tìm kiếm
```
elas.search (index, type, term);
```