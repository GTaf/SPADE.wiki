The CamFlow reporter collects provenance from [CamFlow](http://camflow.org/) on Linux systems. 

This reporter is built automatically when **SPADE**'s top-level `make` command is issued.

### Requirements

CamFlow has to be installed, for more information about installing CamFlow, please see [CamFlow documentation](https://github.com/CamFlow/documentation/blob/master/README.md)

You must then have CamFlow running, and producing output through a socket or a file. For this you have to be sure that in `/etc/camflowd.ini` the `output` option is set to `log` or `fifo`.

Then you must also ensure that CamFlow output is set up for SPADE, for this again in `/etc/camflowd.ini` the `format` option must be `spade_json` and **not** `w3c`. For this you can use the following command

```
sed -i -e '/format=/s/=.*/=spade_json/' /etc/camflowd.ini
```

You can also change the default location of CamFlow output, we will asssume for the following that you are using the standard location `/tmp/audit.log`

### Real-time collection

The Audit reporter can be started using **SPADE**'s controller:

```
-> add reporter CamFlow /tmp/audit.log
Adding reporter Audit... done
```

The reporter will transform records from CamFlow into an [[Open Provenance Model|http://openprovenance.org]] representation. The details of the key-value annotations are available on CamFlow documentation.

