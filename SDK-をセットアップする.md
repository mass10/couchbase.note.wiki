##SDK をセットアップする

[公式](http://docs.couchbase.com/developer/c-2.4/download-install.html#c-download-install) を参照してセットアップ用スクリプトをダウンロードしたら実行。

```
# wget http://packages.couchbase.com/clients/c/couchbase-csdk-setup
# sudo perl couchbase-csdk-setup
```

- lsb_release が無いというエラーが報告されるが、パッケージシステム=RPM、OS=64bit という情報が正しく読み取られているようなので無視した。

```
# yum install python-devel
# pip install couchbase
```
