PodSecurityContextは、Pod(全てのコンテナ)に対するセキュリティ設定。

## runAsUser
コンテナのプロセスのUIDを指定する。<br>
指定されていない場合はコンテナイメージに指定されているものを使う。

## runAsGroup
コンテナのプロセスのGIDを指定する。<br>
指定されていない場合は実行時のデフォルトが使用される。

## runAsNonRoot
rootでの実行を拒否する。<br>
Trueを指定した場合、コンテナのプロセスがRootで動いてるかをチェックする。Rootで動作した場合、起動に失敗する。

## supplementalGroups
コンテナのプロセスのGIDに加えて追加したいgroupsをリストで指定する。

## fsGroup
ファイルシステムのグループを指定する。
emptyDir、PresistentVolume, volumeMountsでも可能

## sysctls
sysctlのパラメータをリストで指定する。<br>
sysctlのパラメータはPOD内のコンテナで共有される。
コンテナランタイムがサポートしてない場合は起動に失敗する。

## seLinuxOptions
SELinuxのコンテキストを指定する。<br>
指定されなかった場合はランダムなコンテキストが割り当てられる。
