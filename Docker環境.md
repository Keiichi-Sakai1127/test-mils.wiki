# WSL導入
### WSL2 (Linux 用 Windows サブシステム)をインストール
管理者権限でPowerShellまたはコマンドプロンプトを起動
下記コマンド実行
```
wsl --install
```
WSL2を規定のバージョンにする
```
wsl --set-default-version 2
```
PCを再起動する

### WSLインストール時にエラーが発生した場合
エラー内容が下記の場合
```
ディスク 'C:\Users\XXXXXXXXXX' を WSL2 にアタッチできませんでした: 指定されたファイルが見つかりません。
Error code: Wsl/Service/CreateInstance/MountVhd/ERROR_FILE_NOT_FOUND
Press any key to continue...
ディストリビューション 'Ubuntu-XXXX' のインストール プロセスが次の終了コードで失敗しました: 4294967295。
Error code: Wsl/InstallDistro/WSL_E_INSTALL_PROCESS_FAILED
```

エラーが発生したディストリビューションの登録を解除する
```
wsl --unregister <DistroName>
```

### Ubuntu-20系のインストール
インストール可能なディストリビューションを確認する
```
wsl --list --online
```
Ubuntu-20系を`<DistroName>`に入力し、実行する
```
wsl --install -d <DistroName>
```
インストール完了後、任意のユーザ名、パスワードを入力する  

### 既定ディストリビューションの変更
既定のディストリビューションを確認する
```
wsl -l -v
```
Ubuntu-20系に変更する
```
wsl --set-default <DistroName>
```

# Docker導入
### Docker リポジトリのセットアップ
apt パッケージインデックス更新
```
sudo apt-get update
```
```
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

### Docker の公式 GPG 鍵を追加
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
```
ls -l /usr/share/keyrings/docker-archive-keyring.gpg
```

### 安定版（stable）リポジトリをセットアップ
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Docker Engine インストール
```
sudo apt-get update
```
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### root ユーザ以外で Docker を管理
```
sudo groupadd docker
```
```
sudo usermod -aG docker <USER>
```

# Docker Compose インストール
インストールディレクトリを作成して、インストール
```
sudo mkdir -p /usr/local/lib/docker/cli-plugins
```
```
sudo curl -SL https://github.com/docker/compose/releases/download/v2.4.1/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
```

実行権限を付与して、シンボリックリンクを作成
```
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```
```
sudo ln -s /usr/local/lib/docker/cli-plugins/docker-compose /usr/bin/docker-compose
```
インストールができているか確認
```
docker-compose --version
```

# トラブルシューティング
### インターネットに接続できない場合
参考：https://aquasoftware.net/blog/?p=1472

管理者権限でPowerShellを起動し、下記コマンドを実行する
```
$targetIfName = 'PANGP Virtual Ethernet Adapter';
# define function
function Get-NetworkAddress {
    param([Parameter(Mandatory, ValueFromPipelineByPropertyName)][string]$IPAddress, [Parameter(Mandatory, ValueFromPipelineByPropertyName)][int]$PrefixLength);
    process {
        $bitNwAddr = [ipaddress]::Parse($IPAddress).Address -band [uint64][BitConverter]::ToUInt32([System.Linq.Enumerable]::Reverse([BitConverter]::GetBytes([uint32](0xFFFFFFFFL -shl (32 - $PrefixLength) -band 0xFFFFFFFFL))), 0);
        [pscustomobject]@{
            Addr = $IPAddress;
            Prfx = $PrefixLength;
            NwAddr = [ipaddress]::new($bitNwAddr).IPAddressToString + '/' + $PrefixLength;
        };
    }
}
# extend route metric
$targetAddresses = Get-NetAdapter -IncludeHidden | Where-Object InterfaceDescription -Match 'Hyper-V Virtual Ethernet Adapter' | Get-NetIPAddress -AddressFamily IPv4 | Get-NetworkAddress;
$targetIfs = Get-NetAdapter -IncludeHidden | Where-Object InterfaceDescription -Match $targetIfName;
$targetIfs | Set-NetIPInterface -InterfaceMetric 2;
$targetIfs | Get-NetRoute -AddressFamily IPv4 | Select-Object -PipelineVariable rt | Where-Object { $targetAddresses | Where-Object { $_.NwAddr -eq (Get-NetworkAddress $rt.DestinationPrefix.Split('/')[0] $_.Prfx).NwAddr } } | Set-NetRoute -RouteMetric 6000;
```