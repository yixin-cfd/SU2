```bash
python -m pip install --user --no-binary=mpi4py --no-cache-dir mpi4py
sudo apt install swig

python3 ./meson.py setup build -Denable-autodiff=true  -Denable-pywrapper=true  -Denable-cgns=true -Denable-tecio=true --prefix=/usr/local/SU2

./ninja -C build install
```