# Multi-Agent Deep RL for Adaptive Traffic Signal Control

This project uses **SUMO**, **Stable-Baselines3 (PPO)**, and **PyTorch Geometric (GAT)** to optimize traffic signal timings.

## 1. Project Overview
Intersections act as agents that gather traffic data (queue length, lane occupancy) and communicate with neighboring intersections using a Graph Attention Network (GAT).

## 2. State Representation & Graph Construction
To handle message passing between intersections effectively, we format our observation into a graph:
- **Nodes (Vertices)**: The intersections (Traffic Lights).
- **Node Features**: The observation vector at each intersection (e.g. `[Queue_length, Avg_Occupancy, Current_Phase, Phase_Duration]`).
- **Edges (Links)**: The roads connecting two intersections.
- **Edge Index**: A standard format in PyTorch Geometric. It is a tensor of shape `[2, num_edges]`.
  
**Example Graph**:
If Intersection `J1` (Node 0) connects to `J2` (Node 1) via a road `E1`, and `J2` connects back via `E2`, the `edge_index` is:
```python
edge_index = torch.tensor([
    [0, 1], # Start Nodes 
    [1, 0]  # End Nodes
], dtype=torch.long)
```
The GAT layer naturally aggregates a node's feature with its neighbors' features weighted by an attention score, producing a localized "traffic awareness" vector.

## 3. Creating a SUMO Testing Ground (`map.net.xml`)
Before running `train.py`, you need a simple map. 
We can construct a basic 2-intersection map using SUMO's `netgenerate` CLI tool, or visually using **NETEDIT**.

### Using NetEdit (Recommended for beginners):
1. Open your terminal or start menu and start `netedit` (from SUMO tools).
2. Click the **Edge Mode** icon (shortcut: `E`).
3. Click to create Node 1 (`J1`), then drag to create Node 2 (`J2`), and finally Node 3 (`J3`).
4. Select the nodes (J1 and J2) and turn them into Traffic Lights. Go to **Traffic Light mode** (shortcut: `T`), click the intersection, and click **Create TLS**.
5. Go to **File -> Save Network** and save it as `map.net.xml` in this project's root folder.

### Using CLI (Netgenerate):
If you want an automatic grid instantly:
```bash
netgenerate --grid --grid.x-number=2 --grid.y-number=1 --grid.x-length=200 --tls.guess --output-file=map.net.xml
```
*This creates 2 intersections, 200m apart, with traffic lights.*

### Adding Routes (`traffic.rou.xml`)
Traffic needs cars. Create a file named `traffic.rou.xml` with boilerplate traffic:
```xml
<routes>
    <vType id="car" accel="0.8" decel="4.5" length="5.0" maxSpeed="20.0" />
    <flow id="flow_1" type="car" begin="0" end="3600" probability="0.1" from="edge_start" to="edge_end"/>
</routes>
```
Make sure `from` and `to` match the edge IDs in your `map.net.xml` (you can find these by inspecting the map in `netedit`).

## 4. Run the code
From the project root:
## 5. Premium Multipage Dashboard

We have upgraded to a professional **Multipage Streamlit Dashboard**, fitting for a final-year project presentation. 

**To launch the Platform:**
1. Activate your virtual environment and install dependencies:
   ```bash
   venv\\Scripts\\activate
   pip install streamlit torch stable-baselines3 pandas altair traci torch-geometric
   ```
2. Run the main dashboard interface:
   ```bash
   streamlit run dashboard.py
   ```
3. Copy the **Local URL** into your browser. 

### Platform Sections:
- **Home:** Overview of the project architecture and technology stack.
- **📊 Live Training (Page 1):** Real-time learning telemetry, allowing you to watch the agent minimize the traffic queue in real-time.
- **⚙️ Simulation Control (Page 2):** Admin controls to regenerate the Map layout or launch the raw SUMO Desktop GUI for manual visual verification.
