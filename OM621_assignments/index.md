# Transportation Cost Analysis and Forecasting
### An analysis of invoice delay and total transportation cost for Dr. Bronner's supply chain team

## **Executive Summary** 
Dr. Bronner’s, a large soap and personal care company in Vista, California, has hired me to help solve the challenge of planning and forecasting transportation costs with third-party logistics and transportation companies. This project uses historical shipment and invoice data to help Gero Leson, the Director of Supply Chain, at Dr. Bronner’s better understand transportation cost patterns and invoice delays. Currently, they face a problem where shipments are sent out and the cost has been incurred, but the invoices are delayed by weeks to months, so they do not have an accurate understanding of upcoming transportation costs.

There are three main parts of this project. In Part I, I developed a clear business story and a storyboard. In Part II, I was supplied with additional shipment and invoice data. In the Python notebook, I cleaned and prepared the data so that we could identify patterns in the invoice delays and invoice amounts. In the exploration, I found that the invoice delay varied a lot by transportation mode, with the longest delays occurring in shipments transported via less than a container load, as well as a pattern in invoice amounts over time, where the total invoice amount typically would peak at the end of the year and drop drastically at the beginning of the year.

In Part III, I created a Power BI dashboard that gives an overview of transportation cost and invoice delay, and forecasts transportation costs for the next 12 months. It includes interactive charts that allow the user to explore historical transportation costs and invoice delays across different transportation modes, origin regions, and business divisions. It also includes a 12-month forecast for total transportation cost so Dr. Bronner’s can gain visibility for budgeting for transportation costs for future months.

## The Storyboard
The storyboard was the first step in understanding the business problem and identifying what Dr. Bronner's supply chain team hopes to get from this project. It is the plan for how I will visualize the finding in Part III, from Part II. 


<img src="plots/storyboard.png" width="500">

## Dr. Bronner's Business Problem (Part I)

Dr. Bronner’s is facing a problem forecasting transportation costs that have been incurred before the invoice is received. The invoices often arrive weeks to months after the shipment is transported. This delay causes uncertainty in the future transportation budget. 

We want the team to understand the gap between transportation costs that have already been incurred and transportation costs that have actually been invoiced. Right now, we understand the gap exists, but it is difficult to see and estimate the amount. By looking at shipment and invoice data, we can help the team better anticipate upcoming transportation costs and have a better understanding of upcoming budgeting decisions. 

This project aims to provide the supply chain team with information that allows them to anticipate and plan for upcoming invoice costs, rather than being surprised and having a delayed reaction.  

## Python Analysis: Transportation Costs and Invoice Delays (Part II)

The Python notebook contains the exploration and findings, with a focus on transportation costs and invoice delay. I began by addressing the missing values by changing them to "missing"; then I calculated invoice delay by finding the difference between the shipping date and invoice date. Then I explored patterns in the transportation cost and invoice delay across different sites, regions, and transportation modes. This step was important because it helps us identify which information will be most helpful to include in the dashboard. 

The invoice delay calculation is very important and was used in the majority of the analysis. First, I converted both date columns to datetime format, then subtracted the shipping date from the invoice date.  

`ship_data["shipping_date"] = pd.to_datetime(ship_data["shipping_date"])`\
`ship_data["invoice_date"] = pd.to_datetime(ship_data["invoice_date"])`\
`ship_data['invoice_delay'] = ship_data['invoice_date'] - ship_data['shipping_date']`\


![delay by mode](https://github.com/kendrakershaw/OM-621-Assignments/blob/main/plots/11_distrib_delay_by_mode.png)

There was a lot of variation in invoice delay across transportation modes. Shipments sent via less-than-container load had the longest median delay at about 8 weeks but ranged from 4 to 13 weeks. Understanding the transportation mode for shipments is important because it appears that there is a relationship between transportation mode and invoice delay. 

![invoice amount by mode](https://github.com/kendrakershaw/OM-621-Assignments/blob/main/plots/12_invoice_amount_over_time.png)

This chart shows invoice amount over time. It shows increases in invoice delay as the end of the year approaches, then a sudden drop at the beginning of the year. It also shows that full container load and less-than-container load have much higher average invoice amounts than the other transportation modes. These are very interesting patterns and can be explored further in the dashboard. 

The Python notebook helps us identify these interesting patterns in invoice delay and amount across different transportation modes. The dashboard will give the stakeholder a way to interact with these findings. 

## Interactive Power BI Dashboard

The Power BI dashboard is a tool that can be used by the supply chain team to understand the transportation costs and delays, and it can be updated with real-time data. It will give Dr. Bronner's an overview of total transportation costs and invoice delays, and most importantly, a 12-month forecast that can help plan future budgeting. 


![Transportation cost](https://github.com/kendrakershaw/OM-621-Assignments/blob/main/pbi/transportation_cost_screenshot.png)
![Delay analysis](https://github.com/kendrakershaw/OM-621-Assignments/blob/main/pbi/invoice_delay_screenshot.png)

These pages give a quick overview of transportation costs and invoice delays. The charts can be filtered so the user can focus on a specific business division or a certain origin site. The user can compare the differences across the different transportation modes. 

![forecast](https://github.com/kendrakershaw/OM-621-Assignments/blob/main/pbi/forecast_screenshot.png)

This page includes a 12-month forecast for Dr. Bronner's total transportation costs. This gives the team an idea of how much the actual transportation cost would be if they are waiting on invoices that are delayed by weeks. If a shipment transported via less-than-container load has a very delayed invoice, it is important that Dr. Bronner's is able to anticipate a high upcoming invoice.  

[Click to view dashboard demo](https://csusm-my.sharepoint.com/:v:/r/personal/kersh006_csusm_edu/_layouts/15/stream.aspx?id=%2Fpersonal%2Fkersh006%5Fcsusm%5Fedu%2FDocuments%2Fdashboard%5Fdemo%2Emp4&share=cQpmZ39mriMIR4NSpuxk0jA9EgUDFkG5qwUJgdQHwA03%2Dlt5dA)\
[Click to download dashboard](https://github.com/kendrakershaw/OM-621-Assignments/blob/main/pbi/final_dashboard.pbix)

## Conclusion
This project ties together story telling with data. Beginning with a clear business problem and plan, then data exploration, and from that identifying which findings are most important to present to the stakeholder. 

Dr. Bronner's now has a dashboard that gives the user an overview of transportation costs and invoice delay and most importantly a forecast for invoice amount. The supply chain team now has more visibility of upcoming costs. 