個々のコンテナに対するセキュリティ設定。

## allowPrivilegeEscalation

親プロセスよりも多くの権限を取得できるようになるかを指定する。<br>
特権モードで実行されていて CAP_SYS_ADMIN のCapabilityをもつ場合、このパラメータは常にTrueになる。<br>
* コンテナをprivilegedで動かすと、nodeのカーネルにフルアクセスできてしまうので避ける

## capabilities
Capabilityの追加や削除を指定できる。<br>
デフォルトはコンテナランタイムから指定されているものが設定される。

## privileged
コンテナを特権モードで動作させるかを指定する。<br>
特権モードのコンテナのプロセスは基本的にホスト上のrootと同等の権限を持つ。

## procMount
コンテナのprocマウントのタイプを指定する。<br>
デフォルトはDefaultProcMountが使用される。<br>
指定できるのは現状は以下の2つだ。
<br>Default : DefaultProcMountは/procをマスクし、ReadOnlyにする。
<br>Unmasked : UnmaskedProcMountは/procのマスク処理をバイパスする。

## readOnlyRootFilesystem
コンテナのルートファイルシステムを読み込み専用にするかを指定する。

## runAsUser
コンテナのプロセスのUIDを指定する。<br>
指定されていない場合はコンテナイメージに指定されているものを使う。

## runAsGroup
コンテナのプロセスのGIDを指定する。<br>
指定されていない場合は実行時のデフォルトが使用される。

## runAsNonRoot
rootでの実行を拒否する。<br>
Trueを指定した場合、コンテナのプロセスがRootで動いてるかをチェックする。<br>
Rootで動作した場合、起動に失敗する。

## seLinuxOptions
SELinuxのコンテキストを指定する。<br>
指定されなかった場合はランダムなコンテキストが割り当てられる。