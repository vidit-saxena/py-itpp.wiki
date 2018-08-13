____________________________________________________________
**AWGN Channel**

import itpp
  
noisevar = 1.0  
awgn_channel = itpp.comm.AWGN_Channel(noisevar)  
qpsk = itpp.comm.QPSK()  
  
transmitted_bits = itpp.randb(20)  
transmitted_signal = qpsk.modulate_bits(transmitted_bits)  
received_signal = awgn_channel(transmitted_signal)  
received_bits = qpsk.demodulate_bits(received_signal)  
____________________________________________________________  
**Tapped Delay Line (TDL) Channel**  
  
import itpp
  
Ts = 130.2e-9  
channel_spec = itpp.comm.Channel_Specification(pyp.comm.CHANNEL_PROFILE.COST259_RAx)  
channel = itpp.comm.TDL_Channel(channel_spec, Ts)  
  
channel.set_norm_doppler(0.01)  
transmitted_signal = itpp.randn_c(10)  
  
coeff = itpp.cmat()  
received_signal = channel(transmitted_signal, coeff)  
____________________________________________________________