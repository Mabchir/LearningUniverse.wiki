# Skye

## Directory

```bash
cd /home/mbchir/dev/nimbee/edu/spark
```

## Files Overview

### Spark

![IMG_2436.jpg](Skye%209754cfdbb093405881be46de13286276/IMG_2436.jpg)

### Assets

![IMG_2437.jpg](Skye%209754cfdbb093405881be46de13286276/IMG_2437.jpg)

### Client

![IMG_2438.jpg](Skye%209754cfdbb093405881be46de13286276/IMG_2438.jpg)

## Build

1. Everything

```markdown
build_all 
```

1. Specific parts of the project (server vs client side) 

```markdown
#client
build_spark_client (this is actually canceled is embeded in 
build_wm_web_cms
#server 
build_rtp_server 
build_wm_apis
build_js_apis
```

1. locally checkout : 

[](https://github.com/hipponot/nimbee/wiki/Spark-World-(skye)-Development)

## Run / Access the VM

1. link to access skye : [https://mbchir.wootmath.com/skye/login?rtn64=L3NreWUvaG9tZQ==](https://mbchir.wootmath.com/skye/login?rtn64=L3NreWUvaG9tZQ==)
2. link to access equivacard: [https://mbchir.wootmath.com/skye/home?startup=equivacards](https://mbchir.wootmath.com/skye/home?startup=equivacards)
3. link to access connect the drops :[https://mbchir.wootmath.com/skye/home?startup=](https://mbchir.wootmath.com/skye/home?startup=equivacards)connect_the_drops

 

## Test accounts

[link to test emails](https://github.com/hipponot/nimbee/wiki/Test-User-Accounts)

## Fast Build Steps

1. Run a full build 

```bash
cd ~/dev/vega/zcripts/deploy
./bin_compat.rb -c <cluster_name> rtp_client wm_web_cms js_apis wm_apis rtp_server
```

1. copy/paste the command it prints out
2. It usually takes ~5-10 minutes - watch for the occasional prompt (sudo prompt, or choose a version.)
3. depending on the files you will be changing set either or both of these watchers : 
    1. `do_cms` watcher for files under `ruby/app/wm_web/cms`
        
        command: 
        
        ```bash
        cd ~/dev/nimbee/edu/ruby/app/wm_web && ./do_cms.rb --debug -c mbchir -w
        ```
        
    2. `build_widget.rb` watcher for files under `edu/web/`
        
        command: 
        
        ```bash
        cd ~/dev/nimbee/edu/web/app/rtp_client; build_widget.rb -f -w -c mbchir
        ```
        
    3. `do_cms` AND `bit` watcher for files under `edu/web-hxbit/`
        
        command: 
        
        ```bash
        cd ~/dev/nimbee/edu/web-hxbit/deploy; bit.js build -w --no-progress-bar
        ```
        

## Questions

Fast Build Questions  

- [ ]  did we have to run `wm_wev_cms` with `update_spark_client` before? assumption no
- [ ]  is `update_spark_client`gone for both regular build and fast build? assumption: yes
- [ ]  how does this change simplify the build and debug process?
- [ ]  not sure I understand this statement “For spark dev, you can choose either the local dev-server / `ASSET_TGT=local`
 flow, or hxbit -> VM via do_cms flow.”
- [ ]  Do we need to change the do cms args in our aliases ? is this exclusive to fast builds? assumption yes and no
- [ ]  What is varnish and what does it do ?
- [ ]  why is there no cluster name in the bit watcher?

Skye Island Integration Questions 

- [ ]  What’s asset prep for ?
- [ ]  The folders under `lib` in both the server side and client (how do they connect and what are they for ) ?
- [ ]  what does `sge` stand for and what purpose do those files serve ?
- [ ]  how does `deploy-server` work ?
- [ ]  why is `gql` only present on the client side ? how come there is no `gql` files on the server side ?
- [ ]  in `spark-world-app`, what is `gem-externs `for ?