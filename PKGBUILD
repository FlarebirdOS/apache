pkgname=apache
pkgver=2.4.65
pkgrel=1
pkgdesc="A high performance Unix-based HTTP server"
arch=('x86_64')
url="https://www.apache.org/dist/httpd"
license=('Apache-2.0')
depends=(
    'apr-util'
    'libxcrypt'
    'nghttp2'
    'openssl'
    'pcre2'
    'zlib'
)
makedepends=(
    'brotli'
    'curl'
    'db'
    'jansson'
    'libxml2'
    'lua'
    'systemd'
)
backup=(
    etc/httpd/conf/httpd.conf
    etc/httpd/conf/extra/httpd-{autoindex,dav,default,info,languages}.conf
    etc/httpd/conf/extra/httpd-{manual,mpm,multilang-errordoc}.conf
    etc/httpd/conf/extra/httpd-{ssl,userdir,vhosts}.conf
    etc/httpd/conf/extra/proxy-html.conf
    etc/httpd/conf/{mime.types,magic}
    etc/logrotate.d/httpd
    etc/systemd/system/httpd.service.d/hardening.conf
)
source=(https://www.apache.org/dist/httpd/httpd-${pkgver}.tar.bz2
    apache.tmpfiles
    httpd.logrotate
    httpd.service
    hardening.conf
    flarebird.layout)
sha256sums=(58b8be97d9940ec17f7656c0c6b9f41b618aac468b894b534148e3296c53b8b3
    63da1a420f4714a3e7af2672d28384419cc7eedbe7bf35baebd02938fabc15bf
    0bbbfae23a917b2fce0bf8f900f60319b50769224a96314e9301a75ccd078e16
    7ae17bd406f3ff321aaf4dbf9cdbaaeeb6fbe4a94c3135ade05a5fe6561b4ee7
    7994b4160a233956da1d805c371b337d0e7d9b8b47275020942664f0f8f0e164
    2f79b4fd6867e0d4837ee7458fb62027293eb47c58900f3288d4a69f5ae8a423)

prepare() {
    cd httpd-${pkgver}

    # set default user
    sed -e 's#User daemon#User http#' \
        -e 's#Group daemon#Group http#' \
        -i docs/conf/httpd.conf.in

    cat ${srcdir}/flarebird.layout >> config.layout
}

build() {
    cd httpd-${pkgver}

    local configure_args=(
        --sbindir=/usr/sbin
        --enable-authnz-fcgi
        --enable-authnz-ldap
        --enable-brotli
        --enable-cache
        --enable-cern-meta
        --enable-cgi
        --enable-cgid
        --enable-dbd
        --enable-deflate
        --enable-disk-cache
        --enable-file-cache
        --enable-http2
        --enable-ident
        --enable-imagemap
        --enable-layout=Flarebird
        --enable-ldap
        --enable-lua
        --enable-md
        --enable-mem-cache
        --enable-mods-shared=all
        --enable-modules=all
        --enable-mpms-shared=all
        --enable-proxy
        --enable-proxy-connect
        --enable-proxy-ftp
        --enable-proxy-http
        --enable-proxy-http2
        --enable-so
        --enable-ssl
        --enable-suexec
        --enable-systemd=static
        --enable-xml2enc
        --with-apr=/usr/bin/apr-1-config
        --with-apr-util=/usr/bin/apu-1-config
        --with-pcre2
        --with-ssl
        --with-suexec-bin=/usr/bin/suexec
        --with-suexec-caller=http
        --with-suexec-docroot=/srv/http
        --with-suexec-gidmin=99
        --with-suexec-logfile=/var/log/httpd/suexec.log
        --with-suexec-uidmin=99
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd httpd-${pkgver}

    make DESTDIR=${pkgdir} install

    install -D -m644 ${srcdir}/httpd.logrotate ${pkgdir}/etc/logrotate.d/httpd
    install -D -m644 ${srcdir}/apache.tmpfiles ${pkgdir}/usr/lib/tmpfiles.d/apache.conf
    install -D -m644 ${srcdir}/httpd.service ${pkgdir}/usr/lib/systemd/system/httpd.service
    install -D -m644 ${srcdir}/hardening.conf ${pkgdir}/etc/systemd/system/httpd.service.d/hardening.conf

    # symlinks for /etc/httpd
    # do we really need this symlink?
    ln -fs /usr/libexec/httpd/modules ${pkgdir}/etc/httpd/modules

    # set sane defaults
    sed -e 's#/usr/libexec/httpd/modules/#modules/#' \
        -e 's|#\(LoadModule negotiation_module \)|\1|' \
        -e 's|#\(LoadModule include_module \)|\1|' \
        -e 's|#\(LoadModule userdir_module \)|\1|' \
        -e 's|#\(LoadModule slotmem_shm_module \)|\1|' \
        -e 's|#\(Include conf/extra/httpd-multilang-errordoc.conf\)|\1|' \
        -e 's|#\(Include conf/extra/httpd-autoindex.conf\)|\1|' \
        -e 's|#\(Include conf/extra/httpd-languages.conf\)|\1|' \
        -e 's|#\(Include conf/extra/httpd-userdir.conf\)|\1|' \
        -e 's|#\(Include conf/extra/httpd-default.conf\)|\1|' \
        -e 's|#\(Include conf/extra/httpd-mpm.conf\)|\1|' \
        -i ${pkgdir}/etc/httpd/conf/httpd.conf

    # allow optional drop-in conf files for local configuration
    install -d ${pkgdir}/etc/httpd/conf/conf.d
    echo "IncludeOptional conf/conf.d/*.conf" >> ${pkgdir}/etc/httpd/conf/httpd.conf

    # cleanup
    rm -r ${pkgdir}/usr/share/httpd/manual
    rm -r ${pkgdir}/etc/httpd/conf/original
    rm -r ${pkgdir}/srv/
    rm -r ${pkgdir}/run
}
