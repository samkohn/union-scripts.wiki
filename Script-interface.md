I'm updating the script interface

```python
@dataclass           
class SignupCell:    
    content: list  # [name, phone+email]
    row: int         
    column: int      
    date: str        
    time: str        
    shift_type: str  
    name: str = None 
    phone: str = None
    email: str = None
```

Config files
```json
{
  "columns": {
    "2": "Wednesday, 10/26"
  },
  "rows": {
    "7": ["10AM - 12PM", "walkthrough"],
    "40": ["5PM - 6PM", "phonebank"]
  },
  "weekend_columns" {
    "22": "Saturday, 10/29"
  },
  "weekend_rows": {
    "7": ["10AM - 1PM", "walkthrough"],
    "40": ["5PM - 6PM", "phonebank"]
  }
}
```
