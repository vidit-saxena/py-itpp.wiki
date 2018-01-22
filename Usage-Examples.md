____________________________________________________________
**AWGN Channel**

from py_itpp import AWGN_Channel  
from py_itpp import QPSK  
from py_itpp import randb  
  
noisevar = 1.0  
awgn_channel = AWGN_Channel(noisevar)  
qpsk = QPSK()  
  
transmitted_bits = randb(20)  
transmitted_signal = qpsk.modulate_bits(transmitted_bits)  
received_signal = awgn_channel(transmitted_signal)  
received_bits = qpsk.demodulate_bits(received_signal)  
____________________________________________________________  
**Tapped Delay Line (TDL) Channel**  
  
from py_itpp import Channel_Specification, TDL_Channel  
from py_itpp import CHANNEL_PROFILE  
from py_itpp import randn_c, cmat  
  
Ts = 130.2e-9  
channel_spec = Channel_Specification(CHANNEL_PROFILE.COST259_RAx)  
channel = TDL_Channel(channel_spec, Ts)  
channel = TDL_Channel(channel_spec, Ts)  
  
channel.set_norm_doppler(0.01)  
transmitted_signal = randn_c(10)  
  
coeff = cmat()  
received_signal = channel(transmitted_signal, coeff)  
____________________________________________________________