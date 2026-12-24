(一) st240環境準備：
1. rhel9 iso , 虛擬機建立三台空殼+一台需裝OS 
2. 下載bastion必要套件：選擇v4.20.18版本 https://mirror.openshift.com/pub/openshift-v4/clients/ocp/ 
   => openshift-client-linux-amd64-rhel9-4.20.18.tar.gz

3. redhat帳戶註冊，並登入https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/auth?client_id=cloud-services&redirect_uri=https%3A%2F%2Fconsole.redhat.com%2F&response_type=code&scope=openid+api.console+api.ask_red_hat+api.graphql&nonce=2158307e-9812-42e9-8c8d-2b1cef11c0a5&state=b109917bde0a446c9e05d0d35c9a24f4&response_mode=fragment 
選擇產品redhat openshift藍色字樣
=> 選擇resource => Downloads => 下載Pull secret.txt

4. 規格：bastion server*1台 (2core,16G Mem) , controlplan/master node*3台 (4core/32G Mem)
5. bastion server requirement: 
   yum iso設定，安裝dnsmasq
6. dns組態內容：/etc/dnsmasq.d
   [root@bason1 dnsmasq.d]# ls
   dns.conf

[root@bason1 dnsmasq.d]# cat dns.conf
host-record=bastion1.onlyu.idv,192.168.1.1
host-record=master22.onlyu.idv,192.168.1.22
host-record=master23.onlyu.idv,192.168.1.23
host-record=master24.onlyu.idv,192.168.1.24
host-record=api.onlyu.idv,192.168.1.28
host-record=api-int.onlyu.idv,192.168.1.28
host-record=apps.onlyu.idv,192.168.1.29
host-record=*.apps.onlyu.idv,192.168.1.29

address=/bastion1.onlyu.idv/192.168.1.1
address=/master22.onlyu.idv/192.168.1.22
address=/master23.onlyu.idv/192.168.1.23
address=/master24.onlyu.idv/192.168.1.24
address=/api.onlyu.idv/192.168.1.28
address=/api-int.onlyu.idv/192.168.1.28
address=/apps.onlyu.idv/192.168.1.29
address=/*.apps.onlyu.idv/192.168.1.29
interface=ens192

7. bastion產收ssh key, #ssh-keygen 會出現產出的路徑備份起來，後面線上網頁初始化會用到
＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝
8. redhat帳戶註冊，並登入https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/auth?client_id=cloud-services&redirect_uri=https%3A%2F%2Fconsole.redhat.com%2F&response_type=code&scope=openid+api.console+api.ask_red_hat+api.graphql&nonce=2158307e-9812-42e9-8c8d-2b1cef11c0a5&state=b109917bde0a446c9e05d0d35c9a24f4&response_mode=fragment 

9. 開始線上網頁填寫建置資訊
   選擇產品redhat openshift藍色字樣
   左半邊選擇"fleet managment" => "Clusters"
a. choose Datacenter => Assisted Installer => create cluster
b. Cluster details: "cluster name" & "base domain" Ex: cluster name is onlyu ; base domain is idv
c. choose ocp version => Number of control plane nodes is "3"
d. Hosts' network configuration  choose Static IP輸入dns相關建置IP資訊
e. 透過add host輸入host vm的mac address & IP , 一共三台
f. 其它套件角色都跳過
g. host discovery(Add host) 用來產生安裝ISO
h. ISO選擇Full Imeage , ssh key把前面bastion產出的key貼上來後，點選Generate Discovery ISO

10. 回到虛擬化平台環境，把ISO掛給三台master node
    a. vm選擇configure地方新增參數 disk.EnableUUID ; Value: true
    b. 三台開始開機會自動按照

#網路配置sample

[root@bason1 ~]# oc get network.config/cluster -o yaml

spec:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  networkType: OVNKubernetes
  serviceNetwork:
  - 172.200.0.0/16
status:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23

  networkType: OVNKubernetes
  serviceNetwork:
  - 172.200.0.0/16



















