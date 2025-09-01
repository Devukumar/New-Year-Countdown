
from datetime import datetime 
def time(dt_str):
    dt=datetime.strptime(dt_str, "%b %d %Y %I:%M %p")
    new_year=datetime(year=dt.year + 1, month=1, day=1, hour=0, minute=0)
    diff=new_year-dt 
    total_seconds=int(diff.total_seconds())
    
    hours=total_seconds//3600 
    minutes=(total_seconds%3600)//60 
    
    print(f"{hours} hours {minutes} minutes")
dt_str=input().strip()
time(dt_str)
