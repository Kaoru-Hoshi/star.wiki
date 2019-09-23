PodSecurityPolicyはクラスタに対してPodセキュリティを制御するリソース。<br>
SecurityContextなどで設定した項目のデフォルト値の設定や制御を行う事ができる。  

## PodSecurityPolicyに設定可能な項目

### allowPrivilegeEscalation
Pod に allowPrivilegeEscalation の設定を許可するかどうか。

### allowedCapabilities
Pod に設定を許可する Linux Capabilities のリスト。

### allowedHostPaths
利用を許可する hostPath のホワイトリスト

### defaultAddCapabilities
デフォルトで追加する Linux Capabilities のリスト

### defaultAllowPrivilegeEscalation
allowPrivilegeEscalationオプションのデフォルトを設定する。

### fsGroup
Pod の fsGroup での設定を制限するかどうか。<br>
MustRunAs, RunAsAny が設定でき、MustRunAs の場合は GID の範囲を指定する。
###### 表1. fsGroup設定可能な項目

|設定項目|内容|
|:-----------|:------------|
| MustRunAs         |少なくとも1つUID の範囲を指定する必要があります。デフォルトを提供せずにFSGroupsを未設定のままにすることができます。<br>すべての範囲に対して検証します。  |
| RunAsAny          | デフォルトはなし。|

### hostIPC
PodがホストIPC名前空間を共有できるかどうかを制御する。<br>
共有した場合、共有メモリー、セマフォ、マップドメモリー、パイプ、ソケット通信などでデータ交換が可能になる。

### hostNetwork
Pod に HostNetwork の利用を許可するかどうか<br>
Podがノードネットワーク名前空間を使用できるかどうかを制御します。<br>
そうすることで、Podはループバックデバイス、ローカルホストでリッスンしているサービスにアクセスでき、同じノード上の他のPodのネットワークアクティビティをスヌープするために使用できます。

### hostPID
PodがホストプロセスID名前空間を共有できるかどうかを制御する。
共有するプロセスIDにシステムコールをおくる事ができる。

### hostPorts
Pod が hostPort として利用可能なポートのレンジを設定する<br>
ホストネットワーク名前空間で許可されるポートの範囲のホワイトリストを提供する。<br>
HostPortRangeのリストとして定義され、最小値（包括的）と最大値（包括的）がある。

### privileged
Pod に privileged の設定を許可するかどうか

### readOnlyRootFilesystem
readOnlyRootFilesystemを強制するかどうか<br>
true を設定した場合、readOnlyRootFilesystem が true に設定されていないものを拒否する

### requiredDropCapabilities
Pod に設定を必須とする drop する Linux Capabilities のリスト

### runAsUser
Pod の runAsUser での設定を制限するかどうか。  
###### 表2. runAsUser設定可能な項目

|設定項目|内容|
|:-----------|:------------|
| MustRunAs         |少なくとも1つUID の範囲を指定する必要があります。最初の範囲の最小値をデフォルトとして使用。<br>すべての範囲に対して検証します。  |
| MustRunAsNonRoot  | root以外のUIDが指定可能。|
| RunAsAny          | デフォルトはなし。|

### seLinux
Pod の seLinux での設定を制限するかどうか。<br>
MustRunAs, RunAsAny が設定でき、MustRunAs の場合は seLinux のラベルを設定する。

### supplementalGroups
Pod の SupplementalGroup での設定を制限するかどうか。<br>
MustRunAs, RunAsAny が設定でき、MustRunAs の場合は GID の範囲を指定する。

### volumes
ボリュームとして利用を許可する volumeplugins のホワイトリスト

### allowedUnsafeSysctls
利用を許可するsysctlカーネルパラメータ<br>
大部分は必ずしもsafeとは考えられず、safe sysctlは今のところ以下のみ<br>kernel.shm_rmid_forced<br>net.ipv4.ip_local_port_range<br>net.ipv4.tcp_syncookies（kernel version 4.4以下ではnamespacedではない）

### defaultAddCapabilities
Add する Linux Capabilities のリスト