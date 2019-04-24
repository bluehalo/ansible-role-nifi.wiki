# Performing a Release
```
git flow release start <version>
git flow release finish <version>
```

# Push new version to Ansible Galaxy
```
ansible-galaxy login
ansible-galaxy import Asymmetrik ansible-role-nifi
```