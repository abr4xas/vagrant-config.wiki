Para agregar soporte a `rethinkdb` escribir esto en consola: 

```bash
aptitude install rethinkdb -y
source /etc/lsb-release && echo "deb http://download.rethinkdb.com/apt $DISTRIB_CODENAME main" | tee /etc/apt/sources.list.d/rethinkdb.list
wget -qO- http://download.rethinkdb.com/apt/pubkey.gpg | apt-key add -
apt-get update
apt-get upgrade -y
cp /etc/rethinkdb/default.conf.sample /etc/rethinkdb/instances.d/instance1.conf
RETHINK=$(cat <<EOF
runuser=rethinkdb
rungroup=rethinkdb
pid-file=/var/run/rethinkdb/rethinkdb.pid
directory=/var/lib/rethinkdb/default
bind=all
server-name=Robbie
EOF
)
echo "${RETHINK}" >> /etc/rethinkdb/instances.d/instance1.conf
/etc/init.d/rethinkdb start
```

Para más info [clic aquí](http://rethinkdb.com/docs/install/ubuntu/).
