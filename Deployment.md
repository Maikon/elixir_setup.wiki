## Setup

Before proceeding with the next steps you need to generate a pair of keys to be used with Terraform as shown before. For more information and steps checkout the [AWS guides](http://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html).

1. Add the credentials you are provided with to the `.aws_credentials` file:
```
export AWS_ACCESS_KEY_ID=<your-access-key>
export AWS_SECRET_ACCESS_KEY=<your-secret-key>
```
Then source the file: `source .aws_credentials`. Alternatively, for ease and just for this tutorial you can add them to the `aws_prod.tf` file in the `provider` section:

```
provider "aws" {
  region = "us-east-1"
  access_key = "access-key"
  secret_key = "secret-key"
}
```
***
2. Run Terraform to create the resources:
```
terraform apply
```
**Note**: Make a note of the printed `public_ip` and `public_dns` at the end of the run of the above command.
***
3. Edit the `host` file and add the ec2 `public_ip` that was generated in the previous step. Also update `ansible_ssh_private_key_file` with full path of the key's location:
```
[elixir-conf-eu-vagrant]
192.168.60.4 ansible_ssh_pass=vagrant ansible_ssh_user=vagrant

[elixir-conf-eu-aws]
<you-public-ip> ansible_user=ubuntu ansible_ssh_private_key_file=<path-to-this-key>/elixir-conf-eu-key.pem
```
***
4. Tell Ansible where to find the configuration for the hosts:
```
export ANSIBLE_HOSTS=$(pwd)/hosts
```
***
5. Test the connection with the EC2 instance:
```
ansible elixir-conf-eu-aws -m ping -u ubuntu
```
Expected output should be something like this:
```
<ec2-ip> | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```
***
6. Provision the EC2 instance using Ansible (password is `password`):
```
ansible-playbook playbooks/prod.yml \
--extra-vars "host=elixir-conf-eu-aws" \
--ask-vault-pass
```
***
7. Create an empty releases folder on your local machine inside `elixir_setup`
```
mkdir releases
```
***
8. Create the distillery configuration for building a release:
```
# inside pharos top level directory
mix release.init
```
***
9. Edit the distillery configuration file (`rel/config.exs`):
```
release :pharos do
  set version: "0.1.0"
  set applications: [
    :runtime_tools,
    pharos_web: :permanent,
    post_service: :permanent,
    twitter: :permanent
  ]
end
```
***
10. From the host machine, build the release on the vagrant development box (password is `password`):
```
ansible-playbook playbooks/build_release.yml \
--extra-vars "host=elixir-conf-eu-vagrant project_dir=pharos app=pharos" \
--ask-vault-pass
```
***
11. Deploy the app to the EC2 instance
```
ansible-playbook playbooks/deploy.yml \
--extra-vars "host=elixir-conf-eu-aws app=pharos"
```
***
12. Check it out! http://your-ec2-public-dns-:8080
***
### Cleanup
At the end, please make sure to remove the resources created with Terraform by running: 
```
terraform destroy
``` 

Thanks! :)