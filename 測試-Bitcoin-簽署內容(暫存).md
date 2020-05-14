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