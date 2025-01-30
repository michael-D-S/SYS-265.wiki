To set up a DHCP server on a pfSense firewall using the Rocky Linux terminal, you'll need to follow these steps. While pfSense itself is a FreeBSD-based firewall system, you would manage the DHCP server on pfSense through its web interface, not directly through the terminal on a Linux box.

However, I understand you might be setting up pfSense in a virtualized environment or configuring the network from a Linux machine. Here's a general step-by-step guide for setting up the DHCP server in pfSense via the pfSense web interface:

### Step 1: Access pfSense Web Interface

1. Open a web browser on your Rocky Linux machine.
2. Navigate to the IP address of your pfSense firewall (e.g., `http://192.168.1.1`).
3. Log in using your pfSense admin credentials.

### Step 2: Set Up DHCP Server on pfSense

1. In the pfSense web interface, go to **Services > DHCP Server**.
2. Select the interface where you want to enable the DHCP server (typically, this would be the interface connected to your LAN, like `LAN`).
3. Enable the DHCP server for the selected interface by checking the box **Enable DHCP server on LAN interface**.
4. Configure the DHCP range:
   - Set the **Range** for the DHCP leases (for example, 192.168.1.100 to 192.168.1.200).
   - Set the **Subnet Mask** if it’s not already set (typically `255.255.255.0` for most networks).
5. Optional settings:
   - Set the **DNS servers** to either pfSense itself (if you want it to handle DNS) or specify external DNS servers (like Google's 8.8.8.8).
   - Configure the **Default Gateway** if necessary (usually pfSense's LAN IP).
   - Set the **Lease Time** for how long devices can hold on to their IP addresses (default is usually fine).

### Step 3: Save Configuration

1. After configuring the DHCP settings, click **Save** at the bottom of the page to apply the changes.

### Step 4: Verify DHCP Server

1. You can verify the DHCP server is functioning correctly by connecting a device to the network that will get its IP address via DHCP.
2. You can also view the DHCP leases by going to **Status > DHCP Leases** in pfSense.

---

If you’re specifically asking about how to set up a DHCP server **on a Linux server (like Rocky Linux)**, you'd typically use **`dhcpd`**, the ISC DHCP server, and configure it via the command line. Let me know if that’s the case, and I can walk you through setting it up on Linux instead!


ChatGPT was used for this instruction*