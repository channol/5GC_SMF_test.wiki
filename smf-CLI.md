Build:
    docker build -t smf_tester -f Dockerfile.tester .

Run Like:

 in container:smf_tester will locad smfsim_mgmt_cfg.json and smfsim_cfg.json, smfsim_mgmt_cfg.json related curl can send msg to smf_tester
     .build/sim/smf_tester

Examples:

curl --http2-prior-knowledge -H "Accept: application/json" -H "Content-type: application/json" -X POST --data '{"action":"CreateContext", "start_supi":"12345678901234", "pdu_sess_id":5}'  http://172.17.0.8:8787/smfsim/mgmt/v1/req

curl --http2-prior-knowledge -H "Accept: application/json" -H "Content-type: application/json" -X POST --data '{"action":"ReleaseContext", "start_supi":"12345678901234", "pdu_sess_id":5}'  http://172.17.0.8:8787/smfsim/mgmt/v1/req

curl --http2-prior-knowledge -H "Accept: application/json" -H "Content-type: application/json" -X POST --data '{"action":"LoadTest", "start_supi":"12345678901234", "start_pei":"33000078901234", "pdu_sess_id":5, "cps":100, "hold_time":20, "idle_time":5, "iteration":1000}'  http://172.17.0.8:8787/smfsim/mgmt/v1/req

curl --http2-prior-knowledge -H "Accept: application/json" -H "Content-type: application/json" -X POST --data '{"action":"SessReportReq", "start_supi":"12345678901234", "pdu_sess_id":5}'  http://172.17.0.3:8787/smfsim/mgmt/v1/req

curl --http2-prior-knowledge -H "Accept: application/json" -H "Content-type: application/json" -X POST --data '{"action":"UdmNotification", "start_supi":"12345678901234", "pdu_sess_id":5}'  http://172.17.0.3:8787/smfsim/mgmt/v1/req


smfctl is a simple CLI to exercise the curl commands by specifying command line arguments.

positional arguments:
  node                  Node to which command is to be send
  {show,create,release,load,log,logsim}
                        Command to execute

optional arguments:
  -h, --help            show this help message and exit
  -s SUPI, --supi SUPI  SUPI or start supi
  -p PDU, --pdu PDU     PDU or start pdu
  -d DNN, --dnn DNN     DNN to connect to
  -c COUNT, --count COUNT
                        Number of executions for exec commands
  -P PEI, --pei PEI     PEI for device
  -C CPS, --cps CPS     Calls per second for load test
  -H HOLD, --hold HOLD  Hold time for load test
  -I IDLE, --idle IDLE  Idle time for load test
  -l LEVEL, --level LEVEL
                        Level to which logging has to be set to


Sample Usage:

  Show subscriber

  smfctl 168.35.25.12 show -s 12345678901234 -p 5

  Create Session

  smfctl 168.35.25.12 create -s 12345678901234 -p 5 -d inet1 -c 1

  Release Session

  smfctl 168.35.25.12 release -s 12345678901234 -p 5 -d inet1 -c 1

  Load Test

  smfctl 168.35.25.12 load -s 12345678901234 -p 5 -d inet1 -c 1 -P 33000078901234 -C 20 -H 20 -I 5

  Change Loglevel of SMF

  smfctl 168.35.25.12 log --level debug

  Change Loglevel of a simulator

  smfctl 168.35.25.12 logsim --level debug

  Statistics Commands:
        smfctl 168.35.25.12 stats -i nudm -t cc  
        smfctl 168.35.25.12 stats -i nudm -t msg  
        smfctl 168.35.25.12 stats -i nudm -t err  
        smfctl 168.35.25.12 stats -i nudm -t dbg  
        smfctl 168.35.25.12 stats -i nudm -t msg-rate  


  Custom Commands
  using the keyword custom allows any random JSON data to be sent to a specified port, URI path with the specified method.
        smfctl 168.35.25.12 custom --port 8585 --path /smf-mgmt-svc/v1/config/global --payload '{"procedure_timer":1, "n4":{"t1_timer":1}}' --method PUT

