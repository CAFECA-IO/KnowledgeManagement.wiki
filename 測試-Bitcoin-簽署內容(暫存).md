- txid X
- inputs 的 script
  - ripmd160後 前面補0 X
  - ripmd160後 後面補0 X

 - 根據 https://medium.com/@bun919tw/transaction-%E7%B0%BD%E7%AB%A0%E7%9A%84%E6%B5%81%E7%A8%8B-45b883e8082a
    - 先產生 raw transaction
  
        ```
        02000000017f52a437c577e854c45f5f297e2631834032e75ef4b6baa0ce9c997213ded8660100000000
        ffffffff0188130000000000001976a91483b84453884257030c39de0917c1ba0170b16b5d88ac00000000
        ```
        sha256 兩次後拿去簽名 X

## Legacy
```
unsignedTx.append(version)
unsignedTx.append(inputData.sha256().sha256())
unsignedTx.append(sequenceData.sha256().sha256())
unsignedTx.append(outpoint)
unsignedTx.append(scriptCode)
unsignedTx.append(UnsafeBufferPointer<UInt64>(start: &amount, count: 1))
unsignedTx.append(nSequence)
unsignedTx.append(outputData.sha256().sha256())
unsignedTx.append(locktime)
unsignedTx.append(UnsafeBufferPointer<UInt32>(start: &hashType, count: 1))
```

## Withness


## Test
- testnet faucet: https://bitcoinfaucet.uo1.net
- transaction decoder: https://live.blockcypher.com/btc/decodetx/

### constants
```
const bitcoin = require('bitcoinjs-lib');

const NETWORK = bitcoin.networks.testnet;
const SEED = 'a1439af884246ec3b47687ecc7b812734cb253d212da73fbe01040cf8cae03a1e6db64fe719227a3be3d6b9c7162b95807640aacac21fab6df34e0ef7f11b278';
```

### Send by Specific Seed(or Private Key)
1. Get bip32 node
  ```
    const hdMaster = bitcoin.bip32.fromSeed(Buffer.from(SEED, 'hex'), NETWORK);
    const key = hdMaster.derivePath("m/44'/1'/0'/0/0");
  ```
2. Create keypair
  ```
    const pair = bitcoin.ECPair.fromPrivateKey(key1.privateKey, { network: NETWORK });
  ```

3. Create transaction
  ```
    const TX = new bitcoin.TransactionBuilder(NETWORK);

    // set testnet
    TX.setVersion(2);

    // see: https://live.blockcypher.com/btc-testnet/address/msXzg2v7w8atUoZUXsDnH5cwTtQ29G5gV9/
    TX.addInput('54a9480e060264837e166bf660afc32e6adbb445aed864559a399ba41fcb310c', 1);

    TX.addOutput('msXRZGkkfBHBqEUpYA9hzcwSuPobrPTqUg', 5000);

    TX.sign(0, pair);
    const rawTx = TX.build().toHex();
    console.log(rawTx);
    /*
      02000000010c31cb1fa49b399a5564d8ae45b4db6a2ec3af60f66b167e836402060e48a95401000000
      6a473044022006319c1e27e63f90ddfd5e9c5793e3dde9570c25652e8075923833e116bd7dae022027
      cd411c8f91d0b28d6606a4eb2b3ac8c2cf17b7eb117c367b0aec415e97cdb8012102eca35556b4545f
      d98175ba00aae323d9ee169cb66d822a2051383072c2868062ffffffff0188130000000000001976a9
      1483b84453884257030c39de0917c1ba0170b16b5d88ac00000000
    */
  ```

### Sign out of library(eg: hardware wallet)
1. Create Incomplete transaction
  ```
    const TX = new bitcoin.TransactionBuilder(NETWORK);

    // set testnet
    TX.setVersion(2);

    // see: https://live.blockcypher.com/btc-testnet/address/msXzg2v7w8atUoZUXsDnH5cwTtQ29G5gV9/
    TX.addInput('54a9480e060264837e166bf660afc32e6adbb445aed864559a399ba41fcb310c', 1);

    TX.addOutput('msXRZGkkfBHBqEUpYA9hzcwSuPobrPTqUg', 5000);

    const incompleteTx = TX.buildIncomplete().toHex();
    /*
      02000000010c31cb1fa49b399a5564d8ae45b4db6a2ec3af60f66b167e836402060e48a9540100000000
      ffffffff0188130000000000001976a91483b84453884257030c39de0917c1ba0170b16b5d88ac00000000
    */
  ```
2. Sign transaction
    double sha256 and Sign transaction

3. Create Fake keypair
  ```
    const fakeECPair = {
      // PublicKey from address
      publicKey: Buffer.from('02eca35556b4545fd98175ba00aae323d9ee169cb66d822a2051383072c2868062', 'hex'),
      // Always return Signature buffer
      sign: () => 
        Buffer.from('da0d148cb6500da4d730bcb4f021a4a3f9cbc75199ab8719e5776b56300873e84b970cb7d16d56fe1524a150b7156
       56fa29a43546ba86852024ba30356f41751', 'hex')
    }
  ```
4. Sign it
  ```
    TX.sign(0, fakeECPair)
    const signedTx = TX.build().toHex();
    /*
      02000000010c31cb1fa49b399a5564d8ae45b4db6a2ec3af60f66b167e836402060e48a954010000006b4830450
      22100da0d148cb6500da4d730bcb4f021a4a3f9cbc75199ab8719e5776b56300873e802204b970cb7d16d56fe15
      24a150b715656fa29a43546ba86852024ba30356f41751012102eca35556b4545fd98175ba00aae323d9ee169cb
      66d822a2051383072c2868062ffffffff0188130000000000001976a91483b84453884257030c39de0917c1ba01
      70b16b5d88ac00000000
    */
  ```

# Refference
- [Blockcypher - Bitcoin Explorer](https://www.blockcypher.com/)