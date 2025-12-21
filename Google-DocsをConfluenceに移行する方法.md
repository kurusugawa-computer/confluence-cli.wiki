# 手順
1. Google DocsからHTMLをダウンロードする

![image](https://github.com/kurusugawa-computer/confluence-cli/assets/6350027/f12248a6-1480-4b9e-bbc4-8c00837fe221)

2. Googleからダウンロードした画像すべてをページにアップロードする。

```
$ confluence attachment create --content_id ${pageId} --dir images
```

拡張子がない画像をアップロードする場合は、`--mime_type`で画像用のMIMEタイプを指定してください。そうしないと、Confluence用XMLでファイルを参照することができません。
https://qiita.com/yuji38kwmt/items/ea09b70a06ac99f9c865


```
$ confluence attachment create --content_id ${pageId} --dir images --mime_type "image/png"
```



3. htmlファイルをConfluence用のXMLに変換する。

```
$ confluence local convert_html ${HTML_FILE} ${XML_FILE}
```


4. Confluenceのページを編集モードにして、"Source Editor"を開く。

![image](https://github.com/kurusugawa-computer/confluence-cli/assets/6350027/170cf216-b532-4861-86c4-1e89beddf276)

5. "Source Editor"に変換した`${XML_FILE}`の中身を入力して、"Apply"ボタンを押す。

以下のコマンドでもページを更新できます。
```
$ confluence page update --content_id ${CONTENT_ID} --xml_file ${XML_FILE}
```

# 備考
* Confluenceに移行したページでは、内部リンクは無効になります。


