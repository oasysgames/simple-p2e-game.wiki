Hardhatプロジェクトを初期化。
```shell
mkdir simple-p2e-game-hh
cd simple-p2e-game-hh

npm init -y
npm install --save-dev hardhat

npx hardhat init

# Note1: プロジェクトタイプは`Create a TypeScript project (with Viem)`を選択
# Note2: `@nomicfoundation/hardhat-toolbox-viem`のインストールを選択
```

[リリースページ](./releases)から最新Verのコントラクトパッケージをインストール。
```shell
npm install --save-dev https://github.com/oasysgames/simple-p2e-game/releases/download/vX.X.X/oasysgames-simple-p2e-game-X.X.X.tgz
```

Hardhat統合用の追加パッケージをインストール。
```shell
npm install --save-dev https://github.com/oasysgames/simple-p2e-game/releases/download/vX.X.X/oasysgames-simple-p2e-game-hardhat-X.X.X.tgz
```

インストールしただけではコンパイル対象にならないためインポート用コードを配置してコンパイラに存在を認識させる。
```bash
cp node_modules/@oasysgames/simple-p2e-game-hardhat/contracts/SimpleP2ETestUtils.sol contracts/
```

テストコードをコピーして動作チェック。
```shell
cp node_modules/@oasysgames/simple-p2e-game-hardhat/test/* test/

npx hardhat test
```

基本的な使い方をテストコードから抜粋。
```typescript
import { deploySimpleP2E, deployMockERC721 } from "@oasysgames/simple-p2e-game-hardhat/test-utils";

describe("TestMyContract", () => {
  it("TestCase", async() => {
    // Deploy SimpleP2E ecosystem with Balancer V2 pool and initial liquidity
    const { woas, poas, smp, p2e, nativeOAS } = await deploySimpleP2E({
      initialLiquidity: {
        woas: parseEther("1000"), // Initial WOAS liquidity
        smp: parseEther("4000"), // Initial SMP liquidity (4:1 ratio)
      },
      p2e: {
        lpRecipient: lpRecipient, // LP token recipient
        revenueRecipient: revenueRecipient, // Revenue recipient
      },
    });

    // Deploy mock NFT contracts for P2E game testing
    const nfts = await deployMockNFTs(p2e.address, 3);
    const nftAddrs = nfts.map((nft) => nft.address);

    // Query price and execute purchase with native OAS payment
    const totalPrice = (await p2e.simulate.queryPrice([nftAddrs, nativeOAS])).result;
    await p2e.write.purchase([nftAddrs, nativeOAS, totalPrice], { value: totalPrice });
  })
})
```
