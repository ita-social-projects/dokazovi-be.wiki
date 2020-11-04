 # Chosen strategy - Git Flow
![](https://camo.githubusercontent.com/ad46e287123c880cc5feab0abe43d838ec332c4d/68747470733a2f2f692e696d6775722e636f6d2f515748395167622e706e67)

***
We have the next branches:

1. **master**
2. **hotfix**
3. **release**
4. **develop**
5. **feature**

All **feature** branches create and merge only from/to **develop** branch.

Working process:

* **Step 1**

  * Clone this repo to your local computer using the next command: `git clone https://github.com/ita-social-projects/dokazovi-be.git`
* **Step 2**

  * Create new **feature** branch from **develop** branch using: `git checkout -b issue_4_feature_name`
  * Added new files and make commits to your **feature** branch using: `git add .`, `git commit -m "commit message"`
  * Push your **feature** branch to remote **develop** using: `git push issue_4_feature_name`
  * If remote **develop** is ahead of your local branch download new commits using: `git pull`
* **Step 3**

  * Make **a pull request (PR)** to remote **develop** using [dokazovi-be](https://github.com/ita-social-projects/dokazovi-be)
  * **Importantly**: 
     * in the case of **PR** to **master/release** branch - use command: `merge`!
     * in the case of **PR** to **develop/hotfix** branch - use command: `squash and merge`!

* **Additional information**

  * [Guide about making correct issues/commits and pull requests](https://github.com/ita-social-projects/dokazovi-fe/wiki/Issue-flow)

***

# Visual representation of different strategies:
## GitHub Flow
![](https://camo.githubusercontent.com/e772800e0691a152d8d9831fb4b786be89f3c9bb/68747470733a2f2f692e696d6775722e636f6d2f6c63706345634d2e706e67)
## GitLab Flow
![](https://camo.githubusercontent.com/35ba5694d7ffbf308e7db80d98ccaa67b5a6c8c9/68747470733a2f2f692e696d6775722e636f6d2f596943345962492e706e67)

***

# Useful links:
* [Git branching strategies](https://pradeeploganathan.com/git/git-branching-strategies/)
* [4 branching workflows for Git](https://medium.com/@patrickporto/4-branching-workflows-for-git-30d0aaee7bf)
* [One Flow strategy](https://www.endoflineblog.com/gitflow-considered-harmful)
* [Branching стратегии в Git](https://bool.dev/blog/detail/git-branching-strategies)
# Extenstion for Git Flow
* [Git Flow extension](https://github.com/nvie/gitflow)