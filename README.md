# st240環境準備：
rhel9 iso , 虛擬機建立三台空殼+一台需裝OS 
規格：bastion server(2core,16G Mem) , controlplan(master node) 4core/32G Mem
redhat帳戶註冊，並登入https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/auth?client_id=cloud-services&redirect_uri=https%3A%2F%2Fconsole.redhat.com%2F&response_type=code&scope=openid+api.console+api.ask_red_hat+api.graphql&nonce=2158307e-9812-42e9-8c8d-2b1cef11c0a5&state=b109917bde0a446c9e05d0d35c9a24f4&response_mode=fragment 
選擇產品redhat openshift藍色字樣
左半邊選擇"fleet managment" => "Clusters"
