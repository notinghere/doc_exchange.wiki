# 交易机制
> https://www.cmegroup.com/confluence/display/EPICSANDBOX/Order+Management

## 订单类型

- limit order
- market-limit
- market order with protection
- stop-limit, or
- stop order with protection.

## Order Qualifier

包含三个属性
- duration - required
- minimum execution quantity - optional
- display quantity - optional

支持的订单条件
- Day Order
- GTC
- GTD
- FAK
- FOK
- Minimum Quantity
- Display Quantity(冰山单)

# 市场状态

> https://www.cmegroup.com/confluence/display/EPICSANDBOX/Market+and+Instrument+States
## Group States

- Pre-Open
- Pre-Open - No Cancel
- Opening
- Open
- Pause
- Close - Not Final
- Close - Final
- Post - Close

## Instrument States

- Pre-Open
- Pre-Open - No Cancel
- Opening
- Open
- Pause
- Close - Not Final
- Close - Final
- Post - Close

# 合约定义
> https://www.cmegroup.com/confluence/display/EPICSANDBOX/Exchange+Traded+Instruments+on+CME+Globex

## Exchange
CME Group exchanges include CME, CBOT, NYMEX, COMEX and KCBT.

## Product Complex (group)

- Agriculture
- Weather
- FX
- Energy
- Equity Indexes
- Metals
- Interest Rates
- Real Estate

## Product Code
The product code identifies the product (asset) upon which the derivative instrument is based. The Product Code may be different for the same underlying asset for futures and options instruments.

## Instrument
An instrument represents the tradable market on which quotes and orders are submitted and filled. 

## Instrument Types
> https://www.cmegroup.com/confluence/display/EPICSANDBOX/Instrument+Types+Available+on+CME+Globex

主要是 期货，跨期期货，期权，跨期期权。







