結論から言うと成功した。  
Addressables.LoadContentCatalogAsyncでカタログのURLを指定するだけで、  
通常通りパスを指定する方法でファイルを持ってくることができた。
# 準備
awsのs3とCloudFrontを使用  
* s3設定  
推奨設定でバケットを作成  
ブロックパブリックアクセス設定だけオフに変更  
* CloudFront設定
Origin domain...作成したs3のバケットを設定  
オリジンアクセス...Legacy access identitiesを指定し、オリジンアクセスアイデンティティで新しいOAIを作成  
バケットポリシーを自動で更新する  
キャッシュビヘイビア...ビューワープロトコルポリシーをRedirect HTTP to HTTPSに変更  
キャッシュキーとオリジンリクエスト...キャッシュポリシーをCachingDisableに変更(ここはCloudFrontのキャッシュ削除ができるようになったら、そのままにしてよさそう)  
ウェブアプリケーションファイアウォール (WAF) ...お金がかかるので、いったんオフ  
料金クラス...北米、欧州、アジア、中東、アフリカを使用  

# Addressableについて
AddressableAssetSettingsのBuildRemoteCatalogとEnableJsonCatalogにチェックを入れる  
AddressablesProfilesを複数作成、RemoteBuildパスとLoadパスをそれぞれ別のパス位置に変更する  
AddressableGroupsを複数作成  
Assets/AddressableAssetsData/AssetGroupsのGroupアセットでIncludeInBuildを切り替える(スクリプトで切り替えられるようにする)  
Addressables.LoadContentCatalogAsyncでカタログのURLを指定する(https://xxx.cloudfront.net/xxxxx/catalog_0.1.0.json)  


