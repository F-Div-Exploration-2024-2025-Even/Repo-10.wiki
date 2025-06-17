import pandas as pd

# Create the data as a list of dictionaries
data = [
    {"Material": "Acrylic Sheet", "Length [m]": 0.3, "Width/Diameter [m]": 0.2, "Thickness [m]": 0.012, "Volume [m³]": 0.00144, "Weight [kg]": 1.44, "Quantity": 2, "Total Weight [kg]": 1.44, "Unit EE [MJ/kg]": 117, "Total EE [MJ]": 168.48},
    {"Material": "Acrylic Sheet (Circular 3cm, 6mm)", "Length [m]": '-', "Width/Diameter [m]": 0.03, "Thickness [m]": 0.006, "Volume [m³]": 0.000025, "Weight [kg]": 0.031, "Quantity": 6, "Total Weight [kg]": 0.031, "Unit EE [MJ/kg]": 117, "Total EE [MJ]": 3.57},
    {"Material": "Acrylic Sheet (Circular 4cm, 3mm)", "Length [m]": '-', "Width/Diameter [m]": 0.04, "Thickness [m]": 0.003, "Volume [m³]": 0.000045, "Weight [kg]": 0.054, "Quantity": 12, "Total Weight [kg]": 0.054, "Unit EE [MJ/kg]": 117, "Total EE [MJ]": 6.35},
    {"Material": "Aluminium Hollow Rod", "Length [m]": 0.15, "Width/Diameter [m]": '-', "Thickness [m]": '-', "Volume [m³]": '-', "Weight [kg]": 0.5, "Quantity": 5, "Total Weight [kg]": 0.5, "Unit EE [MJ/kg]": 191, "Total EE [MJ]": 95.5},
    {"Material": "L Clamp", "Length [m]": '-', "Width/Diameter [m]": '-', "Thickness [m]": '-', "Volume [m³]": '-', "Weight [kg]": 0.04, "Quantity": 1, "Total Weight [kg]": 0.04, "Unit EE [MJ/kg]": 153, "Total EE [MJ]": 6.12},
]

# Convert to DataFrame
df = pd.DataFrame(data)

# Save to CSV
df.to_csv("embodied_energy_table.csv", index=False)

# Optionally, save as Markdown table for GitHub README
df.to_markdown("embodied_energy_table.md", index=False)

# Display the DataFrame
print(df)