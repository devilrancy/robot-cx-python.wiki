## Here will see how to setup your RHEL Linux to work with Robot Framework and cx_Oracle

### Index:

<!-- MDTOC maxdepth:6 firsth1:0 numbering:0 flatten:0 bullets:1 updateOnSave:1 -->

- [1. Configure **Oracle Instant Client**](#config-oracle-instantclient)
  - [1.1. Download the Oracle Instant Client RPM Packages](#oracle-pack-download)
  - [1.2. Install the Download Oracle Instant Client RPM Packages](#oracle-pack-installation)
  - [1.3. Setup Environment Variables required](#setup-env-vars)
- [2. Install **pip** module for Python Package Management](#pip-installation)
  - [2.1. Download the pip python file](#pip-file-down)
  - [2.2. Install the downloaded pip python file](#pip-file-install)
- [3. Install required Robot Framework & supporting Libraries](#rf-installation)
  - [3.1. Create a requirements file](#req-file-create)
  - [3.2. Install all the requirements](#req-file-installation)

<!-- /MDTOC -->

### Content:

#### 1. Configure **Oracle Instant Client**

#### 1.1. Download the Oracle Instant Client RPM Packages

    > curl -O http://repo.dlt.psu.edu/RHEL5Workstation/x86_64/RPMS/oracle-instantclient12.1-basic-12.1.0.1.0-1.x86_64.rpm
    > curl -O http://repo.dlt.psu.edu/RHEL5Workstation/x86_64/RPMS/oracle-instantclient12.1-devel-12.1.0.1.0-1.x86_64.rpm

#### 1.2. Install the Download Oracle Instant Client RPM Packages

    > sudo rpm -ivh *.rpm

#### 1.3. Setup Environment Variables required

    > echo export LD_LIBRARY_PATH=/usr/lib/oracle/12.1/client64/lib/ >> ~/.bashrc
    > echo export ORACLE_HOME=/usr/lib/oracle/12.1/client64 >> ~/.bashrc
    > echo export PATH=$ORACLE_HOME/bin:$PATH >> ~/.bashrc

  This also throws them into the bashrc so they will be there next time. 