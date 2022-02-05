# troubleshooting

## SELinux - Stuck in Powersave

Possible platforms with issue: RHEL, Fedora, CentOS, RockyLinux, QubesOS, Debian, Ubuntu and OpenSUSE

Initial bug report posted for search engine indexing for problem solving: 
https://github.com/JakeRoggenbuck/auto-clock-speed/issues/166

**Describe the bug**

Something broke and acs is now always in powersave in both run and monitor

**To Reproduce**

Steps to reproduce the behavior:
1. Ran command 'sudo acs run' or `acs moniotr -g`
2. Specific condition `regardless of situation`
3. See error

**Expected behavior**

ACS in powersave regardless of circumstances

**Screenshots**

![image](https://user-images.githubusercontent.com/43869232/151722694-c92f780f-5096-4114-917c-68896927ac35.png)

**On Laptop**

Version 0.1.7 latest main

```
type=AVC msg=audit(num.993:136): avc: denied { read open } for pid=1054 comm="(acs)" path="/home/name/.cargo/bin/acs" dev="drive" ino=2438319 scontext=system_u:system_r:init_t:s0 tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0
```

### Solution
https://github.com/JakeRoggenbuck/auto-clock-speed/issues/166#issuecomment-1028408438

