## プラグイン更新
```
docker exec redmine bundle install --jobs=4 --without development test && \
docker exec redmine bundle exec rake redmine:plugins:migrate RAILS_ENV=production && \
docker exec redmine passenger-config restart-app /usr/src/redmine
```

## プラグイン追加（例:Redmine persist wiki format plugin）
```
git clone --depth 1 \
 https://github.com/pinzolo/redmine_persist_wfmt \
 ./plugins/redmine_persist_wfmt && \
docker exec redmine bundle install --jobs=4 --without development test && \
docker exec redmine bundle exec rake redmine:plugins:migrate RAILS_ENV=production && \
docker exec redmine bundle exec rake pwfmt:persist_all FORMAT=textile RAILS_ENV=production && \
docker exec redmine passenger-config restart-app /usr/src/redmine
```

## github webhookの設定方法
```
git clone --depth 1 \
 https://github.com/koppen/redmine_github_hook.git \
 ./plugins/redmine_github_hook && \
docker exec redmine bundle install --jobs=4 --without development test && \
docker exec redmine bundle exec rake redmine:plugins:migrate RAILS_ENV=production && \
docker exec redmine bundle exec rake pwfmt:persist_all FORMAT=textile RAILS_ENV=production && \
docker exec redmine passenger-config restart-app /usr/src/redmine
```
```
docker-compose exec redmine bash
ssh-keygen -t rsa -C sippu242@gmail.com
cat /root/.ssh/id_rsa.pub
-> githubに公開鍵を登録
cp /root/.ssh/id_rsa /home/redmine/.ssh/id_rsa
chown redmine:redmine /home/redmine/.ssh/id_rsa
vi /home/redmine/.ssh/config
-----------------------
Host github.com
  User git
  HostName github.com
  IdentityFile ~/.ssh/id_rsa
  PasswordAuthentication no
-----------------------
---- check connection ------
ssh github.com
chown redmine:redmine /home/redmine/.ssh/config
------- 以下redmineユーザで作業 -----------
su - redmine
chown redmine:redmine repositories/

----- repositoryをbareでclone ----------
cd /usr/src/redmine/repositories/
git clone --bare git@github.com:ictc/mima-community-bus-pbl2020.git

----- 手動更新 ---------
cd /usr/src/redmine/repositories/mima-community-bus-pbl2020.git
git fetch origin 'refs/heads/*:refs/heads/*'
```
### github-webhook

プロジェクトID確認方法
```http://pbl.ict.ehime-u.ac.jp:8000/projects.xml?limit=100```
にアクセスする！
githubでsettings -> webhooks -> new webhook
でPayload URLに以下を設定
```http://your.domain.com/github_hook?project_id=your_project_id```

## REF
[最新の Redmine 4 を Docker 公式イメージで運用する](https://qiita.com/bezeklik/items/b9d75ee74e0ae4c6d42c)