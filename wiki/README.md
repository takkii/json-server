<div align="center">
  <p><h1>JSON RESTful Server.</h1></p>
  <img src="../images/tools.gif">
</div>

メッセージは、日本語で書きます。

```markdown
# GitHubから複製します①
git clone git@github.com:takkii/newworld.git
cd newworld
bundle install
heats make json-server takkii json-server
heats branch json-server takkii json-server dev

# GitHubから複製します②
git clone git@github.com:takkii/json-server.git

# package.jsonを更新します。
cd json-server
npm install -g npm-check-updates
ncu -u

# yarnを利用して、依存ライブラリを解消します。
yarn install
yarn upgrade

# jsonフォルダを作り直すときに使ってください。
mkdir json && touch ./json/types.json && cd json && echo {"password": "cdae648a-7d2f-40c8-bcc8-297335e27f67"} > types.json && cd ..

※ passwordはuuidです。対象箇所を適宜変更してください。

# 実行ファイルに書き込みを許可します。
cd json-server/bin
chmod +x *
chmod +x uuid
chmod +x jnserver

# 書き込み許可されたか実行してみます。(uuidを生成します)
cd json-server/bin
./uuid
Generated UUID: 8c21bdba-603f-4ada-af11-d6cdb25e0d7a

# npmパッケージをインストールします。
npm install -g ts-node
npm install -g deno

# 実行ファイルに移動します。
cd json-server/bin

# ts-node/jnserverを実行します①
ts-node --allow-env=. jnserver 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67

# ts-node/jnserverを実行します②
ts-node --allow-all jnserver 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67

# deno/jnserverを実行します①
deno --allow-env=. jnserver 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67
Allow? [y/n/A] (y = yes, allow; n = no, deny; A = allow all net permissions) > A
> 私はAを選択します

# deno/jnserverを実行します②
deno --allow-all jnserver 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67

> listening on 1337

# コアに移動します。
cd json-server/lib

# ts-node/server.tsを実行します①
ts-node server.ts 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67

# ts-node/server.tsを実行します②
deno run --allow-env=. server.ts 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67
Allow? [y/n/A] (y = yes, allow; n = no, deny; A = allow all net permissions) > A
> 私はAを選択します

# ts-node/server.tsを実行します③
deno run --allow-all server.ts 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67

> listening on 1337

# ts-node/jns.tsを実行します①
ts-node jns.ts

# deno/jns.tsを実行します②
deno run --allow-env=. jns.ts
Allow? [y/n/A] (y = yes, allow; n = no, deny; A = allow all net permissions) > A
> 私はAを選択します

# deno/jns.tsを実行します③
deno run --allow-all jns.ts

> listening on 1337

# プロセスを永続化するパッケージをインストールします。
npm install -g forever

# foreverは、プロセスを永続的に実行します。
forever start -v -c ts-node jnserver 1337 cdae648a-7d2f-40c8-bcc8-297335e27f67

# 永続的に実行したプロセスを停止します。
forever stop jnserver
```

```zsh
curl -X POST -D - -d '{"id":1,"date":"2025年11月3日 : 13時47分33秒 : 月曜日","mask":"Not Yet Another Software design of Computer","input":"metaphor","created_at":"2025-11-03T04:47:33.227Z","updated_at":"2025-11-03T04:47:33.227Z"}' http://localhost:1337/groups
HTTP/1.1 200 OK
Connection: close
Content-Length: 0
Date: Sun, 09 Nov 2025 23:10:47 GMT
```

```zsh
curl -X GET -D - -d '{"id":1,"date":"2025年11月3日 : 13時47分33秒 : 月曜日","mask":"Not Yet Another Software design of Computer","input":"metaphor","created_at":"2025-11-03T04:47:33.227Z","updated_at":"2025-11-03T04:47:33.227Z"}' http://localhost:1337/groups
HTTP/1.1 200 OK
Content-Length: 216
Content-Type: application/json
Connection: close
Date: Sun, 09 Nov 2025 23:11:07 GMT

{"id":1,"date":"2025年11月3日 : 13時47分33秒 : 月曜日","mask":"Not Yet Another Software design of Computer","input":"metaphor","created_at":"2025-11-03T04:47:33.227Z","updated_at":"2025-11-03T04:47:33.227Z"}
```

```zsh
curl -X GET -D - http://localhost:1337/groups
HTTP/1.1 200 OK
Content-Length: 216
Content-Type: application/json
Connection: close
Date: Sun, 09 Nov 2025 23:11:30 GMT

{"id":1,"date":"2025年11月3日 : 13時47分33秒 : 月曜日","mask":"Not Yet Another Software design of Computer","input":"metaphor","created_at":"2025-11-03T04:47:33.227Z","updated_at":"2025-11-03T04:47:33.227Z"}
```

```zsh
curl -X PUT -D - -d '{"id":1,"date":"2025年11月3日 : 13時47分33秒 : 月曜日","mask":"Not Yet Another Software design of Computer","input":"metaphor","created_at":"2025-11-03T04:47:33.227Z","updated_at":"2025-11-03T04:47:33.227Z"}' http://localhost:1337/groups
HTTP/1.1 200 OK
Connection: close
Content-Length: 0
Date: Sun, 09 Nov 2025 23:11:45 GMT
```

```zsh
curl -X GET -D - http://localhost:1337/groups
HTTP/1.1 200 OK
Content-Length: 216
Content-Type: application/json
Connection: close
Date: Sun, 09 Nov 2025 23:12:02 GMT

{"id":1,"date":"2025年11月3日 : 13時47分33秒 : 月曜日","mask":"Not Yet Another Software design of Computer","input":"metaphor","created_at":"2025-11-03T04:47:33.227Z","updated_at":"2025-11-03T04:47:33.227Z"}
```

```zsh
curl -X DELETE -D - http://localhost:1337/groups
HTTP/1.1 200 OK
Connection: close
Content-Length: 0
Date: Sun, 09 Nov 2025 23:12:20 GMT
```

```zsh
curl -X GET -D - http://localhost:1337/groups
HTTP/1.1 404 Not Found
Connection: close
Content-Length: 0
Date: Sun, 09 Nov 2025 23:12:39 GMT
```

```zsh
# aは文字列型ではないためメッセージあり
curl -X POST -D - -d '{a:1}' http://localhost:1337/foo
HTTP/1.1 400 Expected property name or '}' in JSON at position 1 (line 1 column 2)
Connection: close
Content-Length: 0
Date: Sun, 09 Nov 2025 23:12:54 GMT
```

```zsh
listening on 1337
POST /groups {
id: 1,
date: '2025年11月3日 : 13時47分33秒 : 月曜日',
mask: 'Not Yet Another Software design of Computer',
input: 'metaphor',
created_at: '2025-11-03T04:47:33.227Z',
updated_at: '2025-11-03T04:47:33.227Z'
} from ::1
GET /groups from ::1
GET /groups from ::1
PUT /groups {
id: 1,
date: '2025年11月3日 : 13時47分33秒 : 月曜日',
mask: 'Not Yet Another Software design of Computer',
input: 'metaphor',
created_at: '2025-11-03T04:47:33.227Z',
updated_at: '2025-11-03T04:47:33.227Z'
} from ::1
GET /groups from ::1
DELETE /groups undefined from ::1
```

```zsh
# コマンドプロンプトで実行します

# ./json
curl -X POST -H "Content-Type: application/json" -d @groups.json localhost:1337/groups
# ./overdrive/json
curl -X POST -H "Content-Type: application/json" -d @data.json localhost:1337/datas
```

```zsh
curl -X GET -D - http://localhost:1337/groups
HTTP/1.1 200 OK
Content-Length: 216
Content-Type: application/json
Connection: close
Date: Tue, 11 Nov 2025 07:10:22 GMT

{"id":1,"date":"2025年11月3日 : 13時47分33秒 : 月曜日","mask":"Not Yet Another Software design of Computer","input":"metaphor","created_at":"2025-11-03T04:47:33.227Z","updated_at":"2025-11-03T04:47:33.227Z"}
```

```zsh
POST /groups {
  id: 1,
  date: '2025年11月3日 : 13時47分33秒 : 月曜日',
  mask: 'Not Yet Another Software design of Computer',
  input: 'metaphor',
  created_at: '2025-11-03T04:47:33.227Z',
  updated_at: '2025-11-03T04:47:33.227Z'
} from ::1
GET /groups from ::1
```

```markdown
# コマンド停止用のショートカットキー
ctrl + c
```

```markdown
yarn licenses v1.22.22
├─ Apache-2.0
│  ├─ @typescript/typescript-win32-x64@7.1.2
│  │  ├─ URL: https://github.com/microsoft/TypeScript.git
│  │  ├─ VendorName: Microsoft Corp.
│  │  └─ VendorUrl: https://www.typescriptlang.org/
│  ├─ npm-check-updates@23.1.1
│  │  ├─ URL: git+https://github.com/raineorshine/npm-check-updates.git
│  │  ├─ VendorName: Tomas Junnonen
│  │  └─ VendorUrl: https://github.com/raineorshine/npm-check-updates
│  └─ typescript@7.1.2
│     ├─ URL: https://github.com/microsoft/TypeScript.git
│     ├─ VendorName: Microsoft Corp.
│     └─ VendorUrl: https://www.typescriptlang.org/
├─ BSD-3-Clause
│  └─ diff@4.0.4
│     └─ URL: git://github.com/kpdecker/jsdiff.git
├─ ISC
│  └─ make-error@1.3.6
│     ├─ URL: git://github.com/JsCommunity/make-error.git
│     ├─ VendorName: Julien Fontanet
│     └─ VendorUrl: https://github.com/JsCommunity/make-error
└─ MIT
   ├─ @cspotcode/source-map-support@0.8.1
   │  └─ URL: https://github.com/cspotcode/node-source-map-support
   ├─ @deno/win32-x64@2.9.10
   │  ├─ URL: git+https://github.com/denoland/deno.git
   │  ├─ VendorName: David Sherret
   │  └─ VendorUrl: https://deno.land/
   ├─ @jridgewell/resolve-uri@3.1.3
   │  ├─ URL: https://github.com/jridgewell/resolve-uri
   │  └─ VendorName: Justin Ridgewell
   ├─ @jridgewell/sourcemap-codec@1.6.0
   │  ├─ URL: git+https://github.com/jridgewell/sourcemaps.git
   │  ├─ VendorName: Justin Ridgewell
   │  └─ VendorUrl: https://github.com/jridgewell/sourcemaps/tree/main/packages/sourcemap-codec
   ├─ @jridgewell/trace-mapping@0.3.9
   │  ├─ URL: git+https://github.com/jridgewell/trace-mapping.git
   │  └─ VendorName: Justin Ridgewell
   ├─ @tsconfig/node10@1.0.14
   │  └─ URL: https://github.com/tsconfig/bases.git
   ├─ @tsconfig/node12@1.0.11
   │  └─ URL: https://github.com/tsconfig/bases.git
   ├─ @tsconfig/node14@1.0.3
   │  └─ URL: https://github.com/tsconfig/bases.git
   ├─ @tsconfig/node16@1.0.4
   │  └─ URL: https://github.com/tsconfig/bases.git
   ├─ @types/node@26.6.12
   │  ├─ URL: https://github.com/DefinitelyTyped/DefinitelyTyped.git
   │  └─ VendorUrl: https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/node
   ├─ acorn-walk@8.3.5
   │  ├─ URL: https://github.com/acornjs/acorn.git
   │  └─ VendorUrl: https://github.com/acornjs/acorn
   ├─ acorn@8.19.2
   │  ├─ URL: git+https://github.com/acornjs/acorn.git
   │  └─ VendorUrl: https://github.com/acornjs/acorn
   ├─ arg@4.1.3
   │  ├─ URL: https://github.com/zeit/arg.git
   │  └─ VendorName: Josh Junon
   ├─ create-require@1.1.1
   │  └─ URL: https://github.com/nuxt-contrib/create-require.git
   ├─ deno@2.9.10
   │  ├─ URL: git+https://github.com/denoland/deno.git
   │  ├─ VendorName: the Deno authors
   │  └─ VendorUrl: https://deno.com/
   ├─ ts-node@10.9.2
   │  ├─ URL: git://github.com/TypeStrong/ts-node.git
   │  ├─ VendorName: Blake Embrey
   │  └─ VendorUrl: https://typestrong.org/ts-node
   ├─ undici-types@8.9.0
   │  ├─ URL: git+https://github.com/nodejs/undici.git
   │  └─ VendorUrl: https://undici.nodejs.org/
   ├─ v8-compile-cache-lib@3.0.1
   │  ├─ URL: https://github.com/cspotcode/v8-compile-cache-lib.git
   │  └─ VendorName: Andrew Bradley
   └─ yn@3.1.1
      ├─ URL: https://github.com/sindresorhus/yn.git
      ├─ VendorName: Sindre Sorhus
      └─ VendorUrl: sindresorhus.com
Done in 0.18s.
```

> _更新履歴: 2026/12/29 🔄_
