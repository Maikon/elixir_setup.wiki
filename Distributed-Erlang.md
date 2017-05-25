# Connecting nodes locally

1. Checkout branch [exercise-4-distributed-erlang](https://github.com/Maikon/pharos/tree/exercise-4-distributed-umbrella)

2. Start Wikipedia search node (or your search service) with a cookie:
```
cd pharos/apps/wikipedia

$ iex --name wiki@127.0.0.1 --cookie cookie -S mix
```
3. Start Pharos with a cookie:
```
cd pharos/apps/pharos_web

$ iex --cookie cookie -S mix phoenix.server
```
# Connecting with a remote node (AWS)

1. Build the release for the search app:
```
ansible-playbook playbooks/build_plain_elixir_release.yml --extra-vars "host=elixir-conf-eu-vagrant project_dir=pharos app=wikipedia"
```

2. Stop and remove previous release from AWS:
```
ssh -i elixir-conf-eu-key.pem ubuntu@<your-host-machine>

bin/pharos stop

rm -rf bin  erl_crash.dump  erts-8.3  lib  releases  var  pharos.tar.gz
```

3. Deploy search service release:
```
ansible-playbook playbooks/deploy_plain_release.yml --extra-vars "host=elixir-conf-eu-aws app=wikipedia"
```

4. Start Erlang Port Mapper Daemon (empd) in your Vagrant development box:
```
epmd -daemon
```

5. Update `pharos_web/config/dev.exs` to point to the remote node (the name you specified in `vm.args`):
```
config :pharos_web, children_nodes: [
  {:"wiki@<your-host-name>", Wikipedia.Search}
]
```

6. Start Pharos locally with the shared cookie:
```
iex --cookie <cookie-specified-inside-vm-args> -S mix phoenix.server
```

7. Connect and issue request at http://localhost:4040/search