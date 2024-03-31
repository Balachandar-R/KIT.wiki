
 1  sudo apt-get update
    2  reboot
    3  cd hadoop
    4  ls
    5  cd //
    6  cd
    7  cd /home/hadoop1/
    8  ls
    9  cd dfsdata/
   10  ls
   11  cd datanode/
   12  ls
   13  cd ..
   14  ls
   15  cd ..
   16  cd tmpdata/
   17  ls
   18  cd dfs/
   19  ls
   20  cd name
   21  ls
   22  cd ..
   23  pwd
   24  ls
   25  cd tmpdata/
   26  ls
   27  cd dfs/
   28  ls
   29  cd ..
   30  cd dfsdata/
   31  ls
   32  cd datanode/
   33  ls
   34  cd ..
   35  $HIVE_HOME/bin/beeline -u jdbc:hive2://localhost:10002
   36  cd apache-hive-3.1.2-bin/bin
   37  $HIVE_HOME/bin/beeline -u jdbc:hive2://localhost:10000
   38  cd Desktop/
   39  ls
   40  cd
   41  wget https://downloads.apache.org/hive/hive-3.1.2/apache-hive-3.1.2-bin.tar.gz
   42  ls
   43  cd hadoop
   44  ls
   45  cd ..
   46  cd
   47  ls
   48  tar xzf apache-hive-3.1.2-bin.tar.gz 
   49  ls
   50  cd apache-hive-3.1.2-bin/
   51  la
   52  pwd
   53  cd 
   54  sudo nano .bashrc
   55  cd apache-hive-3.1.2-bin/
   56  l
   57  cd ..
   58  sudo nano .bashrc
   59  source ~/.bashrc 
   60  echo $HIVE_HOME
   61  echo $JAVA_HOME
   62  cd hadoop
   63  ls
   64  pwd
   65  cd
   66  cd apache-hive-3.1.2-bin/
   67  ls
   68  cd bin
   69  ls
   70  sudo nano hive-config.sh 
   71  cd
   72  hdfs dfs -mkdir /tmp
   73  hdfs namenode -format
   74  cd hadoop/sbin/
   75  ./start-all.sh 
   76  ./stop-all.sh 
   77  cd hadoop
   78  cd ..
   79  ls
   80  cd logs/
   81  ls
   82  cd ..
   83  ls
   84  cd etc/
   85  ls
   86  cd hadoop/
   87  ls
   88  sudo nano core-site.xml 
   89  sudo nano hdfs-site.xml 
   90  sudo nano mapred-site.xml 
   91  sudo nano yarn-site.xml 
   92  cd
   93  cd hadoop/sbin/
   94  cd
   95  hdfs namenode -format
   96  cd hadoop/sbin/
   97  ./start-all.sh 
   98  cd
   99  cd /home/hadoop1/
  100  ls
  101  cd dfsdata/
  102  ls
  103  cd datanode/
  104  ls
  105  cd ..
  106  ls
  107  cd tmpdata/
  108  ls
  109  pwd
  110  cd ..
  111  cd /home/hadoop1/dfsdata/datanode/
  112  ls
  113  cd current/
  114  ls
  115  cd ..
  116  cpwd
  117  pwd
  118  cd
  119  hdfs dfs -mkdir /tmp
  120  hdfs dfs -chmod g+w /tmp
  121  hdfs dfs -mkdir -p /user/hive/warehouse
  122  hdfs dfs -ls -ltr
  123  hdfs dfs -ls -ltr /tmp
  124  hdfs dfs -ls  /tmp
  125  hdfs dfs -ls /tmp
  126  hdfs dfs -ls /tmp/
  127  cd $HIVE_HOME/conf
  128  ls
  129  nano hive-default.xml.template
  130  cp hive-default.xml.template hive-site.xml
  131  cd ..
  132  hive
  133  cd
  134  cd \$HIVE_HOME/bin
  135  cd $HIVE_HOME/bin
  136  hive
  137  schematool -initSchema -dbType derby
  138  hdfs dfs -chmod -g+w /user/hive/warehouse
  139  cd
  140  hdfs dfs -chmod -g+w /user/hive/warehouse
  141  hdfs fs -chmod -g+w /user/hive/warehouse
  142  hdfs dfs -chmod g+w /user/hive/warehouse
  143  cd $HIVE_HOME/conf/
  144  schematool -initSchema -dbType derby
  145  ls
  146  sudo nano hive-site.xml 
  147  sudo vi hive-site.xml 
  148  sudo edit hive-site.xml 
  149  sudo gedit hive-site.xml 
  150  schematool -initSchema -dbType derby
  151  cd
  152  cd $HIVE_HOME/bin
  153  hive
  154  hiveserver2 
  155  hive
  156  ls
  157  sudo nano hive-config.sh 
  158  cd ..
  159  ls
  160  cd conf/
  161  ls
  162  sudo nano hive-site.xml 
  163  sudo gedit hive-site.xml 
  164  cd ..
  165  cd bin
  166  hive
  167  cd ..
  168  cd conf/
  169  sudo gedit hive-site.xml 
  170  cp hive-default.xml.template hive-site.xml
  171  hive
  172  sudo nano hive-site.xml
  173  sudo gedit hive-site.xml
  174  hive
  175  cd ..
  176  hive
  177  cd bin
  178  hive
  179  cd..
  180  cd ..
  181  cd conf/
  182  sudo gedit hive-site.xml
  183  cd ..
  184  cd bin
  185  hive
  186  cd  ..
  187  sudo gedit hive-site.xml
  188  cd conf/
  189  sudo gedit hive-site.xml
  190  cd ..
  191  cd bin
  192  hive
  193  hiveserver2
  194  cd ..
  195  cd conf/
  196  sudo gedit hive-site.xml
  197  cd ..
  198  cd bin
  199  hiveserver2 
  200  beeline -u jdbc:hive2://localhost:10000
  201  beeline -u jdbc:hive2://localhost:10002
  202  cd apache-hive-3.1.2-bin/conf/
  203  ls
  204  sudo gedit hive-site.xml 
  205  cd
  206  netstat -ntpl | grep "10000"
  207  sudo apt install net-tools
  208  netstat -ntpl | grep "10000"
  209  sudo netstat -ntpl | grep "10000"
  210  sudo netstat -ntpl | grep "10002"
  211  sudo netstat -ntpl | egrep "10002"
  212  sudo netstat -ntpl 
  213  python --version
  214  python -version
  215  python
  216  $HADOOP_HOME/
  217  cd $HADOOP_HOME
  218  ls
  219  la
  220  ls
  221  cd sbin/
  222  ls
  223  cd ..
  224  ls
  225  cd etc/
  226  ls
  227  cd hadoop/
  228  ls
  229  cd ..
  230  ls
  231  cd li
  232  cd lib
  233  ls
  234  cd native/
  235  ls
  236  cd
  237  clear
  238  hadoop -version
  239  hadoop --version
  240  ls
  241  cd hadoop
  242  ls
  243  hadoop --version
  244  ls
  245  cd bin/
  246  hadoop
  247  hadoop --version
  248  cd ..
  249  cd sbin/
  250  ls
  251  hadoop
  252  hadoop version
  253  cd
  254  hadoop version
  255  hive version
  256  cd $HIVE_HOME
  257  hive version
  258  cd
  259  clear
  260  ls
  261  cd /tmp/
  262  ls
  263  cd ..
  264  cd
  265  sudo vi sample.txt
  266  nano sample.txt
  267  ls
  268  ls -l
  269  nano mapper.py
  270  nano reducer.py
  271  ls
  272  pwd
  273  echo "Java Java prog prog" | /home/hadoop1/mapper.py
  274  sudo echo "Java Java prog prog" | /home/hadoop1/mapper.py
  275  sudo chmod 777 /home/hadoop1/mapper.py 
  276  ls
  277  echo "Java Java prog prog" | /home/hadoop1/mapper.py
  278  sudo apt-get install python3.6
  279  python -version
  280  python --version
  281  python
  282  python --version
  283  python
  284  python3
  285  python3 -version
  286  python3 --version
  287  echo "Java Java prog prog" | /home/hadoop1/mapper.py
  288  ls
  289  mv mapper.py mapper.py
  290  echo "Java Java prog prog" | /home/hadoop1/reducer.py
  291  sudo chmod 777 reducer.py 
  292  sudo chmod 777 sample.txt 
  293  ls
  294  python3
  295  clear
  296  ls
  297  pwd
  298  vi /home/hadoop1/reducer.py 
  299  sudo nano /home/hadoop1/reducer.py 
  300  sudo nano /home/hadoop1/mapper.py 
  301  echo "java bala java one"| /home/hadoop1/mapper.py 
  302  sudo nano /home/hadoop1/mapper.py 
  303  echo "java bala java one"| /home/hadoop1/mapper.py 
  304  sudo nano /home/hadoop1/mapper.py 
  305  python
  306  python3
  307  ls
  308  nano
  309  nano mapper.py 
  310  echo "java bala java one"| /home/hadoop1/mapper.py 
  311  nano reducer.py 
  312  echo "java bala java one"| /home/hadoop1/reducer.py 
  313  echo "java bala java one"| /home/hadoop1/reducer.py
  314  echo "java bala java one"| /home/hadoop1/mapper.py 
  315  echo "java bala java one"| /home/hadoop1/reducer.py
  316  nano reducer.py 
  317  echo "java bala java one"| /home/hadoop1/reducer.py
  318  echo "foo foo quux labs foo bar quux" | /home/hadoop1/mapper.py 
  319  echo "foo foo quux labs foo bar quux" | /home/hadoop1/reducer.py 
  320  python
  321  python3
  322  echo "foo foo quux labs foo bar quux" | /home/hadoop1/reducer.py 
  323  nano reducer.py 
  324  python3
  325  clear
  326  echo "foo foo quux labs foo bar quux" | python3 /home/hadoop1/mapper.py | sort -k1,1 | python3 /home/hadoop1/reducer.py 
  327  nano mapper.py 
  328  echo "foo foo quux labs foo bar quux" | /home/hadoop1/mapper.py 
  329  echo "foo foo quux labs foo bar quux" | python3 /home/hadoop1/mapper.py | sort -k1,1 | python3 /home/hadoop1/reducer.py 
  330  nano mapper.py 
  331  echo "foo foo quux labs foo bar quux" | python3 /home/hadoop1/mapper.py | sort -k1,1 | python3 /home/hadoop1/reducer.py 
  332  echo "foo foo quux labs foo bar quux" | /home/hadoop1/mapper.py 
  333  echo "foo foo quux labs foo bar quux" | /home/hadoop1/reducer.py 
  334  echo "foo foo quux labs foo bar quux" | python3 /home/hadoop1/mapper.py | sort -k1,1 | python3 /home/hadoop1/reducer.py 
  335  cd /home/hadoop1/
  336  cd hadoop
  337  cd sbin/
  338  ls
  339  ./start-all.sh
  340  cs
  341  cd
  342  ls
  343  pwd
  344  cat sample.txt 
  345  cat sample.txt| python3 /home/hadoop1/mapper.py | sort -k1,1 | python3 /home/hadoop1/reducer.py 
  346  cd /home/hadoop1/hadoop/sbin/
  347  pwd
  348  hdfs dfs -mkdir /wc_in_python
  349  hdfs dfs -copyFromLocal /home/hadoop1/sample.txt /wc_in_python
  350  hdfs dfs -ls /
  351  sudo chmod 777 /home/hadoop1/mapper.py /home/hadoop1/reducer.py 
  352  managre
  353  sudo chmod 777 /home/hadoop1/mapper.py /home/hadoop1/reducer.py 
  354  ls -ltr
  355  ls -ltr /home/hadoop1/
  356  hadoop jar 
  357  hadoop version
  358  ls
  359  cd ..
  360  cd sbin/
  361  cd FederationStateStore/
  362  ls
  363  cd ..
  364  cd..
  365  ls
  366  cd ..
  367  ls
  368  cd bin/
  369  ls
  370  cd ..
  371  ls
  372  cd etc/
  373  ls
  374  cd hadoop/
  375  ls
  376  cd ..
  377  ls
  378  cd ..
  379  ls
  380  cd lib
  381  ls
  382  cd native/
  383  ls
  384  cd examples/
  385  ls
  386  cat wordcount-simple 
  387  cd ..
  388  ls
  389  cd ..
  390  ls
  391  cd ..
  392  cls
  393  ls
  394  cd cd libexec/
  395  ls
  396  cd libexec/
  397  ls
  398  cd
  399  cd hadoop
  400  ls
  401  find /-name 'hadoop-streaming*.jar'
  402  find / -name 'hadoop-streaming*.jar'
  403  find / -name 'sample.txt'
  404  find /home/hadoop1/hadoop -name 'hadoop-streaming*.jar'
  405  cd
  406  ls
  407  pwd
  408  cd /home/hadoop1/hadoop/sbin/
  409  hadoop jar /home/hadoop1/hadoop/share/hadoop/tools/lib/hadoop-streaming-3.3.3.jar -input /wc_in_python/sample.txt -output /wc_in_python/wc_output -mapper /home/hadoop1/mapper.py -reducer /home/hadoop1/reducer.py 
  410  hdfs dfs -cat /wc_output
  411  hdfs dfs -ls /wc_output
  412  hdfs dfs -ls /wc_in_python/wc_output
  413  hdfs dfs -cat /wc_in_python/wc_output/part-00000
  414  ls
  415  ./start-yarn.sh
