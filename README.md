#property copyright "GoldBot"
#property version "1.00"

#include <Trade/Trade.mqh>

CTrade trade;

input double LotSize = 0.01;

int fastMA, slowMA, rsiHandle;

int OnInit()
{
   fastMA = iMA(_Symbol, PERIOD_M5, 20, 0,
                MODE_EMA, PRICE_CLOSE);

   slowMA = iMA(_Symbol, PERIOD_M5, 50, 0,
                MODE_EMA, PRICE_CLOSE);

   rsiHandle = iRSI(_Symbol, PERIOD_M5, 14,
                    PRICE_CLOSE);

   return INIT_SUCCEEDED;
}

void OnTick()
{
   // GoldBot strategy will be added here.
}
