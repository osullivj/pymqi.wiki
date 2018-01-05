https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html
    ID: i-0833b667ad4543990
    PubDNS: ec2-54-186-33-127.us-west-2.compute.amazonaws.com
    // Created PPK from PEM
    Host: ec2-user@ec2-54-186-33-127.us-west-2.compute.amazonaws.com
    Category/Connection/Auth: PPK file
    
    pymqi zip: https://github.com/dsuch/pymqi/archive/master.zip
        curl -L https://github.com/dsuch/pymqi/archive/master.zip > pymqi.zip
        // -L for redirects
        unzip pymqi.zip
        
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compile-software.html
    sudo yum groupinstall "Development Tools"
    
Get MQ client 7.5 from IBM download centre: needed IBM ID for this
    Upload to AWS S3, then use curl to download to AWS host
    Unzip, then install the RH pkgs: NB need Runtime, SDK & Client
        sudo ./mqlicense.sh
        sudo rpm -i MQSeriesRuntime-7.5.0-8.x86_64.rpm
        sudo rpm -i MQSeriesSDK-7.5.0-8.x86_64.rpm
        sudo rpm -i MQSeriesClient-7.5.0-8.x86_64.rpm
        // Now we have an /opt/mqm dir!
        // Uninstall
        sudo rpm -e MQSeriesSDK-7.5.0-8.x86_64
        sudo rpm -e MQSeriesRuntime-7.5.0-8.x86_64
        
Building
    # NB AWS Linux has Python 2.7 x64 build in
    cd pymqi-master/code
    python setup.py build
    
    # Needs IAM EC2 AdministratorAccess credentials (EC2Admin)
    # attach IAM role to EC2 instance in console
    # https://console.aws.amazon.com/iam/home?#/roles$new?step=permissions&selectedService=EC2&selectedUseCase=EC2
    aws s3 cp pymqe.so s3://wmq
    
    