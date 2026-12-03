==============
janus-gateway
==============

Janus Gateway RPM https://github.com/meetecho/janus-gateway


Building RPMs
=============

The `Make RPMs workflow`_ builds the CentOS 7 RPMs on pushes to ``master``,
pull requests, and release tag pushes. Download the source and binary RPMs
from the ``janus-gateway-rpms`` artifact on the workflow run page.

To release a new RPM, update the upstream commit, ``Version``, ``Release``,
and ``%changelog`` in ``janus-gateway.spec`` as needed. Commit the changes and
push the release tag. The tag must start with a digit and contain no hyphens
(for example, ``0.16.5``).

To rebuild an existing release, select **Run workflow** on ``master`` and
enter its tag in ``release_tag``. Leave the field empty to build ``master``.

When publishing credentials are configured, untagged ``master`` builds go to
``testing`` and release builds go to ``updates``. Pull request builds produce
downloadable artifacts only.

.. _Make RPMs workflow: https://github.com/NethServer/janus-gateway/actions/workflows/make-rpms.yml


Configuration
=============

Example configuration files are in ``/opt/janus/etc/janus``

Install and start the service
=============================

The RPM installs a systemd unit. To enable it and start the service run :: 

    # systemctl enable --now janus-gateway

The service *is not* restarted automatically after RPM upgrades. Remember to run ::

    # systemctl restart janus-gateway


Detailed trace
==============

It is possible to build the RPM with additional libraries that send to standard output a detailed trace
and detect memory leaks and faults. This is useful for upstream developers to debug a server crash.

For a local debug build, run ``rpmbuild`` with additional compilation flags: ::

    $ rpmbuild -ba -D 'dist .ns7' -D 'dbgflags -O0 -fno-omit-frame-pointer -g3 -ggdb3 -fsanitize=address,undefined' janus-gateway.spec

The build requires a modern GCC version with libasan and libubsan dependencies. On CentOS 7 it is possible to install it from SCLo.

See ``.github/workflows/make-rpms.yml`` for the CentOS 7 builder image.

Once the RPM with additional libraries is installed:

1. Add a local systemd unit override fragment,
   by running ``systemctl edit janus-gateway.service``. ::

    [Service]
    Environment="SOFIA_DEBUG=9"
    ExecStart=
    ExecStart=/bin/bash -c 'exec /opt/janus/bin/janus -o -d 7 -L /dev/null &>/var/log/janus-trc.log.$$$$'

   As alternative copy the above fragment to
   ``/etc/systemd/system/janus-gateway.service.d/override.conf``
   and run ``systemctl daemon-reload``.

2. Check the changes are in place: ::

    systemctl cat janus-gateway

3. Restart the service (when possible): ::

    systemctl restart janus-gateway

4. Check the status. The current log file is ``/var/log/janus-trc.log.PIDNUM``, where ``PIDNUM`` is 
   the server main process PID: ::

    systemctl status janus-gateway

To clean up the above setup: ::

    rm -f /etc/systemd/system/janus-gateway.service.d/override.conf
    systemctl daemon-reload

Then restart the service.

