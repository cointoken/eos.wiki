1、git源码
   git clone https://github.com/EOSIO/eos --recursive
   git submodule update --init --recursive

2、编译
   cd eos
   ./eosio_build.sh

   2.1 错误处理
     
       问题1  mkdir: cannot create directory ‘cmake-build’: File exists
	      Unable to create directory /tmp/mongo-c-driver-1.10.2/cmake-build.
	      Exiting now.
       解决：  sudo rm -rf /tmp/mongo*
      
