# Development
1. Developer creates feature branch such as: https://github.com/chainmaporg/cmp/tree/feature-10-11
2. Developer makes changes locally and test fine and then create a Pull Request (PR) for pushing into the branch
3. Developer review the the changes and merge into the branch
4. The integrator merge the feature branch into master branch and deploy into integration

# Deployment

1. Create Node.js env
2. Create MySQL
3. Deploy code
4. Test

# Operation

Server 1 (web server)

0. Login:
   ssh gezhao@<ip> (telenav...)

1. Check if the server running
*    ps -ef |grep www (check processes)
*    cd /home/deploy/cmp
*    more mynode.log (check log)
*    sh  startNode.sh (start up)

2. Check if the news is fine
   curl -o eee "http://<ip>:3000/news/top/5"

Server 2 (search server)
0. Login:
*    search@<ip> (mypn...)
*    content@<ip> (chainmap...)
      
   
1. Check if the process is running
*    ps -ef |grep newstest
*    ps -ef |grep job_postings
*    ps -ef |grep challenges
*    ps -ef |grep knowledge
*    ps -ef |grep news
*    ps -ef |grep solr


2. Startup process
*   /home/content/temp/sample/lib
*   java -jar news.jar 90 /home/public_repo/news/
*   java -jar job_postings.jar /home/public_repo/job_postings/
*   java -jar challenges.jar /home/public_repo/challenges/
*   java -jar knowledge.jar /home/public_repo/knowledge/
*   cd /home/search/script; python jsonindexer.py -p /home/public_repo