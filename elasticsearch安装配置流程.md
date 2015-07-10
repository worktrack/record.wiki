elasticsearch安装配置流程

#下载es
wget https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-1.6.0.tar.gz
tar -zxvf elasticsearch-1.6.0.tar.gz
#安装head插件，可以通过http://ip:9200/_plugin/head/查看es状态及索引
elasticsearch-1.6.0/bin/plugin -install mobz/elasticsearch-head
#安装ik分词插件，官网下载https://github.com/medcl/elasticsearch-analysis-ik/archive/v1.2.6.tar.gz，用java手工编译或者直接用maven: mvn clean package
cd elasticsearch-1.6.0/plugins/
mkdir analysis-ik
cd analysis-ik
#将编译好的elasticsearch-analysis-ik-1.2.6.jar上传到analysis-ik目录
#配置字典，将下载目录中的ik目录拷贝到ES_HOME/config目录下面
#打开ES_HOME/config/elasticsearch.yml文件，在文件最后加入如下内容：
    
index:
  analysis:                   
    analyzer:      
      ik:
          alias: [ik_analyzer]
          type: org.elasticsearch.index.analysis.IkAnalyzerProvider
      ik_max_word:
          type: ik
          use_smart: false
      ik_smart:
          type: ik
          use_smart: true
index.analysis.analyzer.default.type: ik
    
#elasticsearch已经安装配置完成
#启动服务
elasticsearch-1.6.0/bin/elasticsearch &