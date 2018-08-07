RPM packages may be available for select platforms based on availability of customer-provided test environments. The package naming scheme will largely follow the Fedora [packaging](https://fedoraproject.org/wiki/Packaging:Naming) and [versioning](https://fedoraproject.org/wiki/Packaging:Versioning) guidelines. In general, a new release of the HPSS connector will support (1) the latest versions of Globus (2) a specific minor version of HPSS (ex. 7.3) and a specific Major version of RHEL. The general package syntax is:

globus-hpss-connector-Major.Minor.Patch-Release.HPSS.RHEL.x86_64

For example, release 2.5 which supports HPSS 7.5 on RHEL 7 would be _globus-hpss-connector-2.5-1.hpss7.5.el7.x86_64_. The dependent Globus versions need not be encoded into the package name.