## React install コマンド
```
npx create-react-app react-tutorial-todoapp
```

## uuid install
同じidなどが追加された場合に通常は重複エラーが出るが、
uuidを使用することで別の値として保存されるようになり、エラーが出ない

①ターミナルで以下コマンド
```
npm install uuid
```

②使用したいページでimportして、使用したいidの部分書き換え
```
import { v4 as uuidv4 } from 'uuid';
uuidv4();
```

参考資料
https://www.npmjs.com/package/uuid


## useState, useRef