1. Authenticate with your OpenShift cluster:

oc login --token=<token> --server=<api-url>

2. Set the IBM entitlement key environment variable:

read -rs -p "Enter IBM Entitlement Key: " IBM_ENTITLEMENT_KEY && export IBM_ENTITLEMENT_KEY && echo

3. Run the playbook:

ansible-playbook deploy_cp4aiops.yml 

# aiops-ansible-deployer
