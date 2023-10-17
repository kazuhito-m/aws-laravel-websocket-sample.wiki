## やりたいこと

- https://blog.adachin.me/archives/47505
- https://qiita.com/Dai_Kentaro/items/29e66962973f67d6e8bf
- https://dev.classmethod.jp/articles/vpc-endpoints-for-ecs-2022/
- https://zenn.dev/yoshinori_satoh/articles/ecs-fargate-vpc-endpoint
- https://blog.serverworks.co.jp/2022/07/08/122037
- https://chariosan.com/2022/03/29/ecs_fargate_vpc_endpoint_cost_bep/

## 実装

### 確認用コマンド

```bash
host [AWSルートユーザID].dkr.ecr.ap-northeast-1.amazonaws.com
host api.ecr.ap-northeast-1.amazonaws.com
host logs.ap-northeast-1.amazonaws.com
host s3.ap-northeast-1.amazonaws.com
```

上記のコマンドを

1. ローカル端末
0. ECSのコンテナ内

を実行し、

- ローカルとコンテナ内で違う結果を返す
- コンテナ内で帰ってくるIPが `52` 始まりでない

という結果となれば、対策完了である。

#### 参考:alpineに `host` コマンドのインストール

```bash
apk add bind-tools
```
