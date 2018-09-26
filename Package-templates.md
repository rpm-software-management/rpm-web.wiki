# Templates for building and (sub) packages 

All rough unfinished ideas

## Devel template
```
%package devel
Summary: Development files for %{name}
%description devel
Development files for package %{name}.
%{description}

%files devel
/usr/include
%{_libdir}/lib*.so
%{_libdir}/lib*.a
%{_mandir}/man2
%{_mandir}/man3
%{_datadir}/pkgconfig
%{_libdir}/pkgconfig
%{_datadir}/cmake
%{_datadir}/vala
```
## Lang Pack template
```
%package lang-%{LANG}
Description: Language files for %{name} in %{LANG}
%files
%{_datadir}/%{name}/${LANG}/*.mo
```
## Debuginfo template

## Noarch template

