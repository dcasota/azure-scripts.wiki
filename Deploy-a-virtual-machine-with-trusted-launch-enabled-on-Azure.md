"Trusted launch is a way to improve the security of generation 2 VMs." This statement [from here](https://docs.microsoft.com/en-us/azure/virtual-machines/trusted-launch-portal) shows how the Azure generation 2 features secure boot, vTPM and VBS were combined. Let's start from the beginning referring to some docs.

What are Azure Generation 2 VMs?
https://docs.microsoft.com/en-us/azure/virtual-machines/generation-2

What's the purpose of trusted launch?
https://docs.microsoft.com/en-us/azure/virtual-machines/trusted-launch

How does secure boot work?
https://docs.microsoft.com/en-us/azure/security/fundamentals/secure-boot

What does the public preview include?
https://docs.microsoft.com/en-us/azure/virtual-machines/trusted-launch

Step-by-step-guide deploy a virtual machine with trusted launch enabled
https://docs.microsoft.com/en-us/azure/virtual-machines/trusted-launch-portal


# Deploy a virtual machine
To deploy a trusted launch vm there is a quickstart template https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2Fquickstarts%2Fmicrosoft.compute%2Fvm-trustedlaunch-linux%2Fazuredeploy.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2Fquickstarts%2Fmicrosoft.compute%2Fvm-trustedlaunch-linux%2FcreateUiDefinition.json

Be aware, not every region supports yet trusted launch ("Creation of VMs with TrustedLaunch security type is not supported in this region.").
