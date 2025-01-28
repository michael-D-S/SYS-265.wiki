# dhcp_check.ps1
# This script retrieves and displays network information including:
# - Named Domain User
# - IPv4 Address
# - DHCP Server's IP
# - Gateway's IP
# - DNS's IP

# Fetch the current logged in user
$user = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name

# Fetch the IP configuration details for the active network adapter
$networkInfo = Get-NetIPConfiguration

# Retrieve the IPv4 Address, DHCP Server, Gateway, and DNS information
$ipv4Address = $networkInfo.IPv4Address.IPAddress
$dhcpServer = $networkInfo.DhcpServer
$gateway = $networkInfo.DefaultGateway.NextHop
$dnsServers = $networkInfo.DNSServer

# Output the gathered information in a user-friendly format
Write-Host "------ Network Information ------"
Write-Host "Named Domain User: $user"
Write-Host "IPv4 Address: $ipv4Address"
Write-Host "DHCP Server IP: $dhcpServer"
Write-Host "Gateway IP: $gateway"
Write-Host "DNS IP(s): $($dnsServers -join ', ')"
Write-Host "---------------------------------"
