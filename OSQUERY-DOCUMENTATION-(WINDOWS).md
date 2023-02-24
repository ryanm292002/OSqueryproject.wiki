## Install the Wazuh Agent on Windows 10
1. In Wazuh, create a new group called “windows”
2. Go to Agents, and deploy a new agent
3. Specify the OS as Windows
4. Specify the server IP as <code>172.16.200.10</code>
5. In PowerShell, run: <code>Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.10-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.10.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.10.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'</code>
6. Then, run <code>NET START WazuhSvc</code>

## Installing OSQuery on Windows 10
### Install Chocolatey
1. Open PowerShell as an administrator
2. Run <code>Get-ExecutionPolicy</code>
3. If it is set to Restricted, run: <code>Set-ExecutionPolicy AllSigned</code>
4. Install Chocolatey with this command: <code>Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))</code>
### Install OSQuery
1. <code>choco install osquery --params='/InstallService'</code>
2. Verify the file C:\Program Files\osquery\ osquery.conf is present
3. Run <code>New-Service -Name "osqueryd" -BinaryPathName "C:\Program Files\osquery\osqueryd\osqueryd.exe --flagfile=C:\Program Files\osquery\osquery.flags"</code> 
4. To start the daemon service: <code>Start-Service osqueryd</code>
5. IMPORTANT: STOP THE SERVICE <code>Stop-Service osqueryd</code>

## Enable OSQuery Integration with Wazuh Manager
1. Open C:\Program Files (x86)\ossec-agent\ossec.conf
2. Edit the config under the "OSQuery Integration" section with the following:

        <wodle name="osquery">
            <disabled>no</disabled>
            <run_daemon>yes</run_daemon>
            <bin_path>C:\Program Files\osquery\osqueryd</bin_path>
            <log_path>C:\Program Files\osquery\log\osqueryd.results.log</log_path>
            <config_path>C:\Program Files\osquery\osquery.conf\</config_path>
            <add_labels>no</add_labels>
        </wodle>


