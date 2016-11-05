1. update the version in `pirate/data.py`
2. commit a tag with the name `vx.y.z`
3. push to master
4. release
```
./setup.py register -r pypi
# select 1 to log in
./setup.py sdist upload -r pypi
rm ~/.pypirc
```