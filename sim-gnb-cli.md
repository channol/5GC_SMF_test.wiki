* start <gnb_id>:                                                                                         send the NGAPsetup to N2MGR  
* reg <gnb_id>:                                                                                           start per UEs for  the registered GNB  
* reg <gnb_id> <ue_num>:                                                                                  start the num UEs for the registered GNB  
* rsc <gnb_id> <ue_id> :                                                                                  start Service request  
* rsc all                                                                                                 start all gnb per ue to Service request  
* rsc range gnb <min_gnbid> <max_gnbid> ue <min_ueid> <max_ueid>:                                         send Service request for UEs within the range  
* ule  <gnb_id> <ue_id> <pdu_session_id> <SST> <DNN>:                                                     send UL PDU SESS ESTABLISH REQ for one UE  
* ulm  <gnb_id> <ue_id> <pdu_session_id> <SST> <DNN>:                                                     send UL PDU SESS MOD REQ for one UE  
* ulr  <gnb_id> <ue_id> <pdu_session_id> <SST> <DNN>:                                                     send UL PDU SESS RELEASE REQ for one UE  
* uld  <gnb_id> <ue_id>:                                                                                  send UL DEREGISTRATION REQ for one UE  
* ule(/ulm/ulr) all <pdu_session_id> <SST> <DNN>:                                                         send UL PDU SESS ESTABLISH REQ for all UEs  
* ule(/ulm/ulr) range gnb <min_gnbid> <max_gnbid> ue <min_ueid> <max_ueid> <pdu_session_id> <SST> <DNN>:  send UL PDU SESS MSG for UEs within the range  
* uld  all:                                                                                               make all the UEs send DEREGISTRATION REQ  
* uerl <gnb_id> <ue_id>:                                                                                  send UE CONTEXT RELEASE REQ for one UE  
* uerl all:                                                                                               make all the UEs disconnected all GNBs  
* r e:                                                                                                    start all gnb  
* r a:                                                                                                    start all gnb and register all ue  
* r s:                                                                                                    start all gnb and ue and setup one session  
* set grate <num>                                                                                         set the number of gnbs per second  
* set urate <num>                                                                                         set the number of Ues per second 
* set plmn <mccmnc>                                                                                       set PLMN ID (ex 310004),defalut PLMN(46001)  
* set imsi <imsi>                                                                                         set starting imsi of simulated ue  
* show stat:                                                                                              show gnb and ue detail status  
* show stat by (ue_s/ue_i/gnb_s/gnb_i <num>)                                                              show stat by ue_state/ue_index/gnb_state/gnb_index  
*            e.g. show stat by ue_s 1 gnb_i 1  (show all idle_ue in gnb[1])                               ue_state  0:not reg 1:ue idle 2:ue connect  
*                                                                                                         gnb_state 0:disconnected 1:connect 2:reg and connect  
* show summary:                                                                                           show gnb and ue summary  
* show ms:                                                                                                show message statistics (recv/send)  
* show ds:                                                                                                show message delay (req/respone)  
* show rate:                                                                                              show gnb and ue setup rate  
* n3                                                                                                      non-3gpp related commands  
* n3 ?                                                                                                    help for non-3gpp related commands   
* set cpe <ip> <gnb id> <ue id> <pdu_session_id>:                                                         add cpe ipaddr to one UE by enodeb id and ue  
* set debug <num>                                                                                         2: SCTP debug print,1: NGAP debug print, 0: disable debug print  
*                                                                                                         4: Security debug print  
* set timer <time> <count>                                                                                set retransmit time/count(default set 0 is not retransmit message)  
* set tac <tac> n-gnb <gnb_num> incr <i_num>                                                              set tac(hex) every <g_num> gnb increments <i_num>.  
* set security <num>                                                                                      set enable(1)/disable(0) NAS security for gNB, default value is 1(enable)  
* set int_algo <num>                                                                                      set UE support integrity algorithm in UE security capability  
*                                                                                                         EIA0(1),EIA1(2),EIA2(4),EIA1 and EIA2 (6),ALL(7),default(0)  
* set enc_algo <num>                                                                                      set UE support encryption algorithm in UE security capability  
*                                                                                                         EEA0(1),EEA1(2),EEA2(4),EEA1 and EEA2 (6),ALL(7),default(0)  
*                                                                                                         If integrity algorithm is set to any value other than 0 then  
*                                                                                                         encryption algorithm will be set to 1  