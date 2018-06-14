____________________________________________________________
**AWGN Channel**

import py_itpp as pyp
  
noisevar = 1.0  
awgn_channel = pyp.comm.AWGN_Channel(noisevar)  
qpsk = pyp.comm.QPSK()  
  
transmitted_bits = pyp.randb(20)  
transmitted_signal = qpsk.modulate_bits(transmitted_bits)  
received_signal = awgn_channel(transmitted_signal)  
received_bits = qpsk.demodulate_bits(received_signal)  
____________________________________________________________  
**Tapped Delay Line (TDL) Channel**  
  
import py_itpp as pyp
  
Ts = 130.2e-9  
channel_spec = pyp.comm.Channel_Specification(pyp.comm.CHANNEL_PROFILE.COST259_RAx)  
channel = pyp.comm.TDL_Channel(channel_spec, Ts)  
  
channel.set_norm_doppler(0.01)  
transmitted_signal = pyp.randn_c(10)  
  
coeff = pyp.cmat()  
received_signal = channel(transmitted_signal, coeff)  
____________________________________________________________