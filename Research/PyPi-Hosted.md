# Research And Instructions for Hosted PyPi Server
[EOS-9602](https://jts.seagate.com/browse/EOS-9602)

Hosted PyPi repository would be a compatible server for pip or easy_install. Wheels, bdists, eggs and accompanying PGP-signatures can be uploaded either with pip, setuptools, twine, pypi-uploader, or simply copied with scp. Authentication can be enabled for remote uploads. 

below docs to refer,
*  https://medium.com/@christianhettlage/setting-up-a-pypi-server-679f1b55b96
*  https://www.linode.com/docs/applications/project-management/how-to-create-a-private-python-package-repository/
*  https://pypi.org/project/pypiserver/