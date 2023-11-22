Welcome to the nfs-subdir-external-provisioner wiki!

oc create namespace nfs-provisioner

oc project nfs-provisioner

helm install my-nfs-provisioner nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \\n--set nfs.server=192.168.15.51 \\n--set nfs.path=/volume1/OCP

NAMESPACE=`oc project -q`

oc adm policy add-scc-to-user hostmount-anyuid system:serviceaccount:$NAMESPACE:nfs-client-provisioner

oc describe scc restricted

oc create -f rbac.yaml

oc create -f class.yaml

oc create -f deployment.yaml

oc get pods -n nfs-provisioner


https://pradiptabanerjee.medium.com/configure-openshift-image-registry-to-use-nfs-ff873fb70926


