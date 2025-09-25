#Perform these step from an ONLINE, entitled, RedHat 9.5+ system registered with Red Hat Network

#Run Reposync Commands
#codeready-builder-for-rhel-9-x86_64-rpms retrieval commands 
reposync --installroot . --newest-only --download-metadata --repoid=codeready-builder-for-rhel-9-x86_64-rpms
reposync --installroot /mnt/everything/_iso/rhel/newest_only/ --newest-only --download-metadata --repoid=codeready-builder-for-rhel-9-x86_64-rpms

#Download/Install OpenvSwitch from EPEL RDO repo as shown (we are using RDO project distribution)
# yumdownloader --assumeyes --destdir=/var/rpm_dir/rdo --resolve http://trunk.rdoproject.org/rdo_release/rdo-release.el9s.rpm
# yumdownloader --assumeyes --destdir=/var/rpm_dir/centos-release-openstack-caracal --resolve centos-release-openstack-caracal
 yumdownloader --alldeps --assumeyes --install-root=/var/rpm_dir/rdo --assumeyes --resolve http://trunk.rdoproject.org/rdo_release/rdo-release.el9s.rpm
 yumdownloader --alldeps --assumeyes --disablerepo=* --installroot=/var/rpm_dir/rdo --resolve http://trunk.rdoproject.org/rdo_release/rdo-release.el9s.rpm
 yumdownloader --alldeps --installroot=/var/rpm_dir/rdo --resolve http://trunk.rdoproject.org/rdo_release/rdo-release.el9s.rpm

#Copy the "/var/rpm_dir" directory to removable media, scan, and then move to dark site host with this command
scp /var/rpm_dir {darksite_host_ip_address}:/var/rpm_dir

#As Admin on dark site host (copy from repo host IP address where the files above were uploaded via SneakerNet)
#Copy the RHEL 9.5 DVD
scp admin@{darksite_host_ip_address}:rhel-9.5-x86_64-dvd.iso .

As Root, copy the above files to your dark site host (or removable media)
#Copy GPG Keys from /etc/pki/rpm-gpg
#Grab the GPG keys for our reposynced repos
rsync -vrlptgoD admin@{darksite_host_ip_address}:/etc/pki/rpm-gpg /etc/pki/

#Mount RHEL DVD ISO for AppStream and BaseOS Repos
mkdir /mnt/disc
echo "/home/admin/rhel-9.5-x86_64-dvd.iso /mnt/disc   iso9660 loop,ro,auto    0 0" >> /etc/fstab
mount -a

#Add EPEL and OpenStack Repos from previously staged repo folder
mkdir /var/rh95repos
sudo scp -r admin@{darksite_host_ip_address}:/var/rh95repos/ /var/
ifconfig -a

#Sync Manually maintained repo config files that point to local filesystem
cd /etc/yum.repos.d/
ls
mkdir orig
mv *.rep* orig/
ls
sudo scp -r admin@{darksite_host_ip_address}:/etc/yum.repos.d/*.repo /etc/yum.repos.d/
ls /etc/yum.repos.d/

#Verify one by one that repos all point ot local silesystem now
cat codeready-builder-for-rhel-9-x86_64-rpms.repo 
# (sample output below)
#[codeready-builder-for-rhel-9-x86_64-rpms]
#name = Red Hat CodeReady Linux Builder for RHEL 9 x86_64 (RPMs)
#baseurl = file:///var/rh95repos/codeready-builder-for-rhel-9-x86_64-rpms
##https://cdn.redhat.com/content/dist/rhel9/$releasever/x86_64/codeready-builder/os
#enabled = 1
#gpgcheck = 1
#gpgkey = file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
##sslverify = 1
##sslcacert = /etc/rhsm/ca/redhat-uep.pem
##sslclientkey = /etc/pki/entitlement/1961026760355714862-key.pem
##sslclientcert = /etc/pki/entitlement/1961026760355714862.pem
#metadata_expire = -1
#enabled_metadata = 1
##sslverifystatus = 1
#

cat epel.repo
# (sample output below)
#[epel]
#name=Extra Packages for Enterprise Linux 9 - $basearch
##centos-nfv-openvswitch  centos-rabbitmq-38  ceph-reef  codeready-builder-for-rhel-9-x86_64-rpms  epel
#metadata_expire=-1
#gpgcheck=1
#enabled=1
#baseurl=file:///var/rh95repos/epel/
#gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-9

dnf repolist

#Use yum to install yum-utils if not yet present
yum install yum-utils

#Update packages from newly downlaoded repos
dnf update -y
sudo dnf install -y epel-release
sudo dnf install -y ansible
sudo dnf install -y ansible-community
sudo dnf list |grep ansible
ansible
 usermod --append -G wheel admin
 exit
 ipmitool
 ipmitool lan print
 exit
 sudo dnf install openscap-scanner scap-security-guide -y
 sudo oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_stig --results rhel9_results.xml --report rhel9_report.html /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml

#Update Cert Authority form a trusted source (most closed sites strongly discourage using self-signed certificates)
curl http://{internal_certificate_Authority_uri}/cacert/certlist.txt | wget -P /etc/pki/ca-trust/source/anchors -i - | update-ca-trust extract

yum-config-manager --enable rhel-9-for-x86_64-baseos-rpms  rhel-9-for-x86_64-appstream-rpms
yum install yum-utils
dnf update
#There should be nothing to do if it all worked as output from 2nd dnf update

#Install OpenSCAP to scan system for vulnerabilities, and remediate as necessary
sudo dnf install openscap-scanner scap-security-guide -y
sudo oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_stig --results rhel9_results.xml --report rhel9_report.html /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml

#Install AIDE
sudo dnf install aide
sudo /usr/sbin/aide --init
sudo cp /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
sudo /usr/sbin/aide --check
#Copy this output below into a script called AIDE_script, change permission, and run

# Remediation is applicable only in certain platforms
if rpm --quiet -q kernel; then

if ! rpm -q --quiet "aide" ; then
    dnf install -y "aide"
fi

if grep -i '^.*/usr/sbin/auditctl.*$' /etc/aide.conf; then
sed -i "s#.*/usr/sbin/auditctl.*#/usr/sbin/auditctl p+i+n+u+g+s+b+acl+xattrs+sha512#" /etc/aide.conf
else
echo "/usr/sbin/auditctl p+i+n+u+g+s+b+acl+xattrs+sha512" >> /etc/aide.conf
fi

if grep -i '^.*/usr/sbin/auditd.*$' /etc/aide.conf; then
sed -i "s#.*/usr/sbin/auditd.*#/usr/sbin/auditd p+i+n+u+g+s+b+acl+xattrs+sha512#" /etc/aide.conf
else
echo "/usr/sbin/auditd p+i+n+u+g+s+b+acl+xattrs+sha512" >> /etc/aide.conf
fi

if grep -i '^.*/usr/sbin/ausearch.*$' /etc/aide.conf; then
sed -i "s#.*/usr/sbin/ausearch.*#/usr/sbin/ausearch p+i+n+u+g+s+b+acl+xattrs+sha512#" /etc/aide.conf
else
echo "/usr/sbin/ausearch p+i+n+u+g+s+b+acl+xattrs+sha512" >> /etc/aide.conf
fi

if grep -i '^.*/usr/sbin/aureport.*$' /etc/aide.conf; then
sed -i "s#.*/usr/sbin/aureport.*#/usr/sbin/aureport p+i+n+u+g+s+b+acl+xattrs+sha512#" /etc/aide.conf
else
echo "/usr/sbin/aureport p+i+n+u+g+s+b+acl+xattrs+sha512" >> /etc/aide.conf
fi

if grep -i '^.*/usr/sbin/autrace.*$' /etc/aide.conf; then
sed -i "s#.*/usr/sbin/autrace.*#/usr/sbin/autrace p+i+n+u+g+s+b+acl+xattrs+sha512#" /etc/aide.conf
else
echo "/usr/sbin/autrace p+i+n+u+g+s+b+acl+xattrs+sha512" >> /etc/aide.conf
fi

if grep -i '^.*/usr/sbin/augenrules.*$' /etc/aide.conf; then
sed -i "s#.*/usr/sbin/augenrules.*#/usr/sbin/augenrules p+i+n+u+g+s+b+acl+xattrs+sha512#" /etc/aide.conf
else
echo "/usr/sbin/augenrules p+i+n+u+g+s+b+acl+xattrs+sha512" >> /etc/aide.conf
fi

if grep -i '^.*/usr/sbin/rsyslogd.*$' /etc/aide.conf; then
sed -i "s#.*/usr/sbin/rsyslogd.*#/usr/sbin/rsyslogd p+i+n+u+g+s+b+acl+xattrs+sha512#" /etc/aide.conf
else
echo "/usr/sbin/rsyslogd p+i+n+u+g+s+b+acl+xattrs+sha512" >> /etc/aide.conf
fi

else
    >&2 echo 'Remediation is not applicable, nothing was done'
fi

echo "0 5 * * * root /usr/sbin/aide  --check | /bin/mail -s \"\$(hostname) - AIDE Integrity Check\" $var_aide_scan_notification_email" >> $CRONTAB

