Welcome to the simple_binary_converter wiki!

# プロジェクトを公開するときのメモ(アップデートの場合は2から)

## 1. 証明書の発行
```
keytool -genkey -v -keystore ./key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias key
```
  
option: 証明書の削除
```
keytool -delete -noprompt -alias key  -keystore ./key.jks
```

## 2. pubspec.yamlの編集
googlePlayへアップロードする際に同じバージョンでビルドしたものはリリースできないため、pubspec.yamlに記載されているversionの項目を編集する。
```yaml
version: 1.0.0+1
```
↓
```yaml
version: 1.0.1+2
```

## 3. ビルド
```
flutter build appbundle
```
`simple_binary_converter/build/app/outputs/bundle`
に出力される。  
今時はbundleというものをアップロードする。apkは使わない。
