```
mkdir mlReconnection
cd mlReconnection
## allocate a compute node with a lot of cores
## CREATE python install script
chmod +x installPython.sh 
./installPython.sh 
vi envPython.sh
source envPython.sh 
echo "import ctypes" | python3.13 --
## CREATE pgkyl install script
chmod +x installPgkyl.sh 
./installPgkyl.sh 
git clone -b cws/rotateAndReflect git@github.com:SCOREC/reconClassifier
source pgkyl/bin/activate
pip install torch
pip install torchvision
pip install --upgrade pip
## CREATE testPgkylTorch.py
python testPgkylTorch.py 
cd reconClassifier/
export PYTHONPATH=$PYTHONPATH:$PWD/pgkylFrontEnd
```