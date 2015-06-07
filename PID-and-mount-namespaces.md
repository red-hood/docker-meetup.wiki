# PID and mount namespaces

## Prepare a busybox environment  
`mkdir -p /container/{1,2}`  
`sudo chmod a+w /container/{1,2}`  
`cd /container/`  
`sudo busybox --install 1; sudo busybox --install 2`  
`mkdir {1,2}/proc`  

## Show PID namespaces  
Still old /proc mount  
`sudo unshare -p -f /container/1/sh`  
`ps w`  
`readlink /proc/self` -- bang!  
`ps w`  

Show process in root namespace  
`ps -q <PID in root ns>  

/proc mount in new process namespace  
`chroot /container/1`  
`mount -t proc  proc /proc`  
`ps w`  

## Do the same stuff in container 2, show which processes are visible where  

## Add mount namespaces  
1. Make sure / is mounted private:  
`sudo mount --make-private /`  
2. Create new mount and PID namespace:  
`sudo unshare -p -m -f /container/1/sh` 
3. Chroot and mount /proc  
`chroot /container/1; mount -t proc  proc /proc`  
4. List mounts in root and container namespace  
`ls /proc` in new namespace  
`ls /container/1/proc/` should be empty  
5. Example with shared root mount  

## TODO
1. Wrapper for capsetp
