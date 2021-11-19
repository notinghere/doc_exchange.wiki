# 期货api文档
> https://www.sgx.com/titan-dt-dc-portal

# 期货交易机制

## 订单

### Block Size
Block size settings in the trading engine determines the smallest tradable amount for an Instrument Series. 
It also determines the maximum volume that can be input for an order, and the lot type.
There are only 4 available lot types:
- Odd Lot
- Round Lot
- Block Lot and
- All or None Lot

### Time Validity
Time validity defines the validity period for an order transaction

### Order Type
A combination of time_validity_n and block_n values would determine the order’s validity in the system

- FOK
- FAK
- AON(All or None)
- FAS(Fill and Store)

## 合约定义

The series structure is made up of the following fields:
- Exchange
- Market
- Instrument Type
- Instrument Class
- Instrument Series

- Instrument Group
- Underlying



