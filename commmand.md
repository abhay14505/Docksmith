# Full demo sequence
sudo rm -f /root/.docksmith/cache/index.json
sudo rm -f /root/.docksmith/images/myapp_latest.json
sed -i '/^# modified$/d' sampleapp/main.py

sudo python3 docksmith.py build -t myapp:latest sampleapp/
sudo python3 docksmith.py build -t myapp:latest sampleapp/
echo "# modified" >> sampleapp/main.py
sudo python3 docksmith.py build -t myapp:latest sampleapp/
sudo python3 docksmith.py images
sudo python3 docksmith.py run myapp:latest
sudo python3 docksmith.py run -e GREETING=Howdy myapp:latest
ls /tmp/docksmith_isolation_test.txt

# Reproducibility
sudo rm -f /root/.docksmith/images/myapp_latest.json
sudo python3 docksmith.py build --no-cache -t myapp:latest sampleapp/
D1=$(sudo cat /root/.docksmith/images/myapp_latest.json | python3 -c "import json,sys; print(json.load(sys.stdin)['digest'])")
sudo python3 docksmith.py build --no-cache -t myapp:latest sampleapp/
D2=$(sudo cat /root/.docksmith/images/myapp_latest.json | python3 -c "import json,sys; print(json.load(sys.stdin)['digest'])")
[ "$D1" = "$D2" ] && echo "REPRODUCIBLE ✅" || echo "NOT reproducible ❌"

# Same isolation primitive
grep -n "pick_isolator(" internal/build/engine.py
grep -n "pick_isolator(" internal/runtime/container.py