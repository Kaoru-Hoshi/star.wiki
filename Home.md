Welcome to the star wiki!
![neko](https://user-images.githubusercontent.com/53036401/66455389-99105a80-eaa5-11e9-8f18-4f311f950e71.jpg)

![画像の説明](https://github.com/Kaoru-Hoshi/star/icon6.png)

<img alt="タイトル" src="https://github.com/Kaoru-Hoshi/star/icon6.png" />

## PodSecurityPolicy
#### Kubernetesクラスタに対してセキュリティポリシーによる制御を行機能です。
例えば、SecurityContextなどで設定した項目のデフォルト値の設定や制御を行う事ができる。  
###### 表1. PodSecurityPolicyに設定可能な項目

|設定項目|型|内容|
|:-----------|:------------|:------------|
| allowPrivilegeEscalation         |bool         |Pod に allowPrivilegeEscalation の設定を許可するかどうか   |
| allowedCapabilities              |string array |Pod に設定を許可する Linux Capabilities のリスト    |
| allowedHostPaths                 |string array | 利用を許可する hostPath のホワイトリスト|
| defaultAddCapabilities           |string array | デフォルトで追加する Linux Capabilities のリスト |
| defaultAllowPrivilegeEscalation  | boolean     |ランタイムのデフォルトに加えて、デフォルトでコンテナに追加される機能。 Dockerランタイムを使用する場合の機能のデフォルトリストについては、Dockerのドキュメントを参照してください。|
| fsGroup                          |             |Pod の fsGroup での設定を制限するかどうか。MustRunAs, RunAsAny が設定でき、MustRunAs の場合は GID の範囲を指定する。|
|hostIPC                           |boolean      |Pod に HostIPC の利用を許可するかどうか|
|hostNetwork                       |boolean      |Pod に HostNetwork の利用を許可するかどうか |
|hostPID                           |boolean      | Pod に HostPID の利用を許可するかどうか|
|hostPorts                         |HostPortRange array|Pod が hostPort として利用可能なポートのレンジを設定する |
|privileged                        |boolean      |Pod に privileged の設定を許可するかどうか|
|readOnlyRootFilesystem            |boolean      |readOnlyRootFilesystemを強制するかどうか|
|requiredDropCapabilities          |string array |Pod に設定を必須とする drop する Linux Capabilities のリスト|
|runAsUser|RunAsUserStrategyOptions| Pod の runAsUser での設定を制限するかどうか。MustRunAs, MustRunAsNonRoot, RunAsAny が設定でき、MustRunAs の場合は UID の範囲を指定する。  |
|seLinux|SELinuxStrategyOptions    |Pod の seLinux での設定を制限するかどうか。MustRunAs, , RunAsAny が設定でき、MustRunAs の場合は seLinux のラベルを設定する。|
|supplementalGroups                |SupplementalGroupsStrategyOptions|Pod の SupplementalGroup での設定を制限するかどうか。MustRunAs, RunAsAny が設定でき、MustRunAs の場合は GID の範囲を指定する。|
|volumes                           |string array  | ボリュームとして利用を許可する volume plugins のホワイトリスト|
|allowedUnsafeSysctls              |string array  |利用を許可するsysctlカーネルパラメータ 大部分は必ずしもsafeとは考えられず、safe sysctlは今のところ以下のみ<br>kernel.shm_rmid_forced<br>net.ipv4.ip_local_port_range<br>net.ipv4.tcp_syncookies（kernel version 4.4以下ではnamespacedではない）  |
|defaultAddCapabilities            |string array  |Add する Linux Capabilities のリスト|

### hostNetwork
PODがノードネットワーク名前空間を使用できるかどうかを制御します。  
そうすることで、ポッドはループバックデバイス、ローカルホストでリッスンしているサービスにアクセスでき、同じノード上の他のポッドのネットワークアクティビティをスヌープするために使用できます。
### hostPID
PODがPID名前空間の他のプロセスIDが見える
他のプロセスがプロセスIDにシステムコールを送ることができる

### hostPorts
ホストネットワーク名前空間で許可されるポートの範囲のホワイトリストを提供します。  
HostPortRangeのリストとして定義され、最小値（包括的）と最大値（包括的）があります。  
デフォルトでは許可されていないホストポート

###### 表2. デフォルトで許可されていてドロップできるLinux機能オプション
|Capability Key|Capability Description|
|:-----------|:------------|
|SETPCAP     |Modify process capabilities.|
