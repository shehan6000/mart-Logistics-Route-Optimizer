# 🚚 Smart Logistics Route Optimizer

An intelligent, multi-vehicle route planning system with real-time traffic simulation, time window constraints, and priority-based optimization. Built with Python and Streamlit for easy deployment on Google Colab or local environments.

## ✨ Features

### Core Functionality
- **Multi-Vehicle Routing**: Automatically distributes deliveries across multiple vehicles based on capacity constraints
- **Priority-Based Optimization**: High, medium, and low priority deliveries with weighted routing
- **Time Window Management**: Respects delivery time slots with wait time calculations
- **Traffic Simulation**: Adjustable traffic levels (low/medium/high) affecting travel times
- **Real-Time Cost Calculation**: Per-vehicle and total route cost tracking
- **Interactive Map Visualization**: Folium-based maps showing delivery locations and optimized routes

### Advanced Features
- **Capacity Constraints**: Weight-based vehicle capacity management
- **Haversine Distance Calculation**: Accurate real-world distance measurements
- **Dynamic Route Recalculation**: Instant re-optimization when parameters change
- **Data Persistence**: Session-based storage for deliveries and vehicles
- **JSON Export**: Export optimized routes for integration with external systems
- **Unassigned Delivery Tracking**: Alerts when deliveries can't fit in available capacity

## 🎥 Demo

### Quick Start Video
Watch the [demo video](#) showing route optimization in action.

### Screenshots

**Dashboard Overview**
```
Main interface with traffic controls, fleet management, and optimization controls
```

**Interactive Map**
```
Folium map showing depot, delivery locations, and optimized routes with color-coded vehicles
```

**Route Details**
```
Detailed route breakdown showing arrival times, distances, and costs per vehicle
```

## 🚀 Installation

### Option 1: Google Colab (Recommended for Quick Start)

1. Open [Google Colab](https://colab.research.google.com)
2. Create a new notebook
3. Run the following cells:

**Cell 1: Install Packages**
```python
!pip install streamlit streamlit-folium folium pyngrok -q
print("✅ Packages installed successfully!")
```

**Cell 2: Create App File**
```python
# Copy the app code from the repository
app_code = '''
# [Insert full app code here]
'''

with open('logistics_app.py', 'w') as f:
    f.write(app_code)

print("✅ App file created successfully!")
```

**Cell 3: Run the App**
```python
from pyngrok import ngrok, conf
import subprocess
import time
import threading

# Get your free ngrok token from https://dashboard.ngrok.com/get-started/your-authtoken
ngrok_token = input("🔑 Enter your ngrok token: ")
conf.get_default().auth_token = ngrok_token

def run_streamlit():
    subprocess.Popen(['streamlit', 'run', 'logistics_app.py', '--server.port', '8501', '--server.headless', 'true'])

print("🚀 Starting app...")
streamlit_thread = threading.Thread(target=run_streamlit, daemon=True)
streamlit_thread.start()
time.sleep(8)

public_url = ngrok.connect(8501)
print(f"\n🌐 Open this URL: {public_url}")
print("\n⚠️ Keep this cell running!")

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    ngrok.kill()
```

### Option 2: Local Installation

#### Prerequisites
- Python 3.8 or higher
- pip package manager

#### Steps

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/smart-logistics-optimizer.git
cd smart-logistics-optimizer
```

2. **Create virtual environment (optional but recommended)**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Run the application**
```bash
streamlit run logistics_app.py
```

5. **Access the app**
Open your browser and navigate to `http://localhost:8501`

### Requirements.txt
```
streamlit>=1.28.0
streamlit-folium>=0.15.0
folium>=0.14.0
pandas>=2.0.0
numpy>=1.24.0
```

## 📖 Usage

### Basic Workflow

1. **Configure Traffic Conditions**
   - Select traffic level from sidebar (low/medium/high)
   - Traffic affects travel time calculations

2. **Manage Fleet**
   - Toggle vehicles on/off in the sidebar
   - Each vehicle has capacity and cost parameters

3. **Review Deliveries**
   - View all deliveries in the "Deliveries" tab
   - Check package counts, weights, and time windows

4. **Add New Deliveries**
   - Navigate to "Add" tab
   - Enter address, coordinates, priority, and other details
   - Use provided test addresses for quick testing

5. **Optimize Routes**
   - Click "🚀 Optimize Routes" in the Routes tab
   - View optimized routes on the map
   - Review detailed route breakdowns per vehicle

6. **Analyze Results**
   - Check total distance, cost, and vehicle utilization
   - Export routes to JSON for external use

### Example Use Cases

#### Scenario 1: Daily Delivery Planning
```python
# Add morning deliveries with tight time windows
- Downtown Hub: 08:00-10:00, High Priority
- West Side: 09:00-12:00, Medium Priority
- East Valley: 08:00-11:00, High Priority

# Optimize with medium traffic
# System assigns to 2 vehicles based on capacity and time constraints
```

#### Scenario 2: Rush Hour Management
```python
# Set traffic to "High" for rush hour periods
# System automatically adjusts travel times
# Routes are recalculated to minimize delays
```

#### Scenario 3: Fleet Capacity Testing
```python
# Disable Vehicle B to test with limited fleet
# System shows unassigned deliveries if capacity insufficient
# Add more vehicles or adjust delivery priorities
```

## 🧮 Algorithm Details

### Optimization Approach

The system uses a **Priority-Weighted Nearest Neighbor Algorithm** with multiple constraints:

#### 1. Distance Calculation
Uses the **Haversine formula** for accurate geographical distances:

```python
def calculate_distance(point1, point2):
    R = 6371  # Earth's radius in km
    lat1, lon1 = radians(point1['lat']), radians(point1['lng'])
    lat2, lon2 = radians(point2['lat']), radians(point2['lng'])
    
    dlat = lat2 - lat1
    dlon = lon2 - lon1
    
    a = sin(dlat/2)**2 + cos(lat1) * cos(lat2) * sin(dlon/2)**2
    c = 2 * asin(sqrt(a))
    
    return R * c
```

#### 2. Route Optimization
For each vehicle, the algorithm:

1. **Starts at depot** at configured start time (default 08:00)
2. **Evaluates all unvisited deliveries** using scoring function:
   ```
   score = (distance × priority_weight) + late_penalty + early_wait_penalty
   ```
3. **Priority weights**:
   - High: 0.6 (40% distance reduction)
   - Medium: 0.8 (20% distance reduction)
   - Low: 1.0 (no reduction)
4. **Selects best scoring delivery** that fits capacity
5. **Calculates arrival time** considering traffic
6. **Adds wait time** if arriving before time window
7. **Repeats** until vehicle full or no more deliveries
8. **Returns to depot**

#### 3. Time Window Handling
```python
# Check if arrival is within time window
window_start, window_end = time_window.split('-')

# Late penalty: significant cost for missing window
late_penalty = max(0, arrival_time - window_end) * 5

# Early wait: minor cost for arriving early
early_wait = max(0, window_start - arrival_time) * 0.5
```

#### 4. Traffic Impact
```python
traffic_multipliers = {
    'low': 1.0,      # Normal conditions
    'medium': 1.3,   # 30% slower
    'high': 1.7      # 70% slower
}

travel_time = (distance / base_speed) * 60 * traffic_multiplier
```

#### 5. Capacity Management
```python
# Check weight constraints before assignment
if current_weight + delivery_weight > vehicle_capacity:
    skip_delivery()
```

### Complexity Analysis

- **Time Complexity**: O(n² × v) where n = deliveries, v = vehicles
- **Space Complexity**: O(n × v) for storing routes
- **Optimization Type**: Greedy with heuristic scoring
- **Scalability**: Suitable for 5-100 deliveries per vehicle

### Algorithm Limitations

1. **Local Optima**: Greedy approach may not find global optimum
2. **No Backtracking**: Doesn't revisit previous decisions
3. **Sequential Assignment**: Vehicles assigned one at a time

### Future Improvements

- Implement **Genetic Algorithm** for global optimization
- Add **2-opt/3-opt** local search refinement
- Support **pickup and delivery** problems
- Enable **multi-depot** routing
- Add **dynamic re-routing** for real-time changes

## 📁 Project Structure

```
smart-logistics-optimizer/
│
├── logistics_app.py          # Main Streamlit application
├── requirements.txt           # Python dependencies
├── README.md                  # This file
│
├── data/                      # Sample data files (optional)
│   ├── sample_deliveries.json
│   └── sample_vehicles.json
│
├── tests/                     # Unit tests (future)
│   ├── test_routing.py
│   └── test_distance.py
│
├── docs/                      # Additional documentation
│   ├── API.md
│   ├── ALGORITHM.md
│   └── DEPLOYMENT.md
│
└── examples/                  # Usage examples
    ├── basic_usage.py
    └── advanced_scenarios.py
```

## 🔌 API Reference

### Core Functions

#### `calculate_distance(point1, point2)`
Calculates Haversine distance between two geographical points.

**Parameters:**
- `point1` (dict): `{'lat': float, 'lng': float}`
- `point2` (dict): `{'lat': float, 'lng': float}`

**Returns:**
- `float`: Distance in kilometers

**Example:**
```python
depot = {'lat': 34.05, 'lng': -118.35}
delivery = {'lat': 34.02, 'lng': -118.48}
distance = calculate_distance(depot, delivery)
# Returns: 21.3 km
```

#### `optimize_route_for_vehicle(deliveries, vehicle, start_time, traffic_level)`
Optimizes route for a single vehicle.

**Parameters:**
- `deliveries` (list): List of delivery dictionaries
- `vehicle` (dict): Vehicle specifications
- `start_time` (int): Start time in minutes since midnight
- `traffic_level` (str): 'low', 'medium', or 'high'

**Returns:**
- `dict`: Route details including stops, distance, cost

**Example:**
```python
result = optimize_route_for_vehicle(
    deliveries=my_deliveries,
    vehicle={'id': 1, 'capacity': 250, 'costPerKm': 2.5},
    start_time=480,  # 08:00
    traffic_level='medium'
)
# Returns: {'route': [...], 'totalDistance': 45.2, 'totalCost': 113.0}
```

#### `optimize_all_routes()`
Optimizes routes for all available vehicles.

**Returns:**
- `None` (updates `st.session_state.optimized_routes`)

**Side Effects:**
- Updates session state with optimized routes
- Distributes deliveries across fleet

### Data Structures

#### Delivery Object
```python
{
    'id': int,
    'address': str,
    'lat': float,
    'lng': float,
    'priority': str,  # 'high', 'medium', 'low'
    'timeWindow': str,  # 'HH:MM-HH:MM'
    'packages': int,
    'weight': float,
    'notes': str
}
```

#### Vehicle Object
```python
{
    'id': int,
    'name': str,
    'capacity': float,  # kg
    'costPerKm': float,  # currency per km
    'available': bool
}
```

#### Route Object
```python
{
    'vehicleId': int,
    'vehicleName': str,
    'stops': list,  # List of delivery objects with timing info
    'distance': float,  # km
    'cost': float,
    'weight': float,
    'capacity': float
}
```

