# PowerShell からインストールする
```
If ((Get-ExecutionPolicy) -eq "Restricted"){
    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
}

# NuGet から Microsoft.Web.WebView2 をインストールする
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
Import-Module PackageManagement
Install-PackageProvider -Name NuGet -Force | Out-Null
Install-Module PowerShellGet -AllowClobber -Force | Out-Null
If ((Get-PackageSource | Where Name -eq nuget.org) -eq $Null){
    Register-PackageSource -Name nuget.org -Location https://www.nuget.org/api/v2 -ProviderName NuGet -Trusted | Out-Null
}
Get-PackageSource -Name nuget.org | Set-PackageSource -Trusted | Out-Null
Install-Package Microsoft.Web.WebView2 -Source https://www.nuget.org/api/v2 | Out-Null
```