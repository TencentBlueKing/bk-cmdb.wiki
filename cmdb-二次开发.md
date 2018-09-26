## 配置平台企业版，社区版与github 代码关系及管理



配置平台将交付版本与github关系内嵌到二进制文件。 可以通过二进制文件获取commit id。

1. 获取commit id

   以企业版本为例

   执行 /data/bkee/cmdb/server/bin/cmdb_adminserver --version 命令

   输出一下结果

    
    Version  :v3.1.1
    Tag      :
    BuildTime:  2018-09-25T12:26:13+0800
    GitHash:    7b2d3582afdeca0fcf3dabcf88c1ead4a7075aef
    RunMode:    product
   
   GitHash 是编译时最后一次提交的commit id
  
    
2. commit id  使用

        1. 使用 git fetch 将 tencent master 更新取回本地
        2. 使用 git checkout -b new_fixed_branch_name  commit id ，产生一个分支

   如果commit id 在github不存，请联系bk助手         
  

3.  提交代码
     
    根据实际情况分为 提交到master， 提交release tag中， 提交到master，release tag两者中
    
    - 提交代码到master 直接提交Push Request到master 分支

    - 提交代码到release tag， 你可以在issue中先提交的你需求，如果需求合理，cmdb团队会在tencent/bk-cmdb仓库中基于release tag 切出来一个分支，用来做Push Request

