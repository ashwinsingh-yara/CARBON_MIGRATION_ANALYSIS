# CFT API Migration Analysis

## Overview
This document analyzes the migration from the current CFT API to the new Assessment/Calculate API, comparing request/response structures and estimating migration effort.

## Current vs New CFT Request Structure

### Current CFT Request Structure (`CFTrequest.json`)
The current request is a **flat structure** that directly maps to the old CFT API:

```json
{
  "machinery": [...],           // Direct array
  "irrigation": [...],          // Direct array  
  "direct_energy": [...],       // Direct array
  "land_management": {...},     // Direct object
  "transport": [...],           // Direct array
  "tree_biomass": [...],        // Direct array
  "co_products": [...],         // Direct array
  "pesticides": [...],          // Direct array
  "farm": {...},                // Direct object
  "crop": {...},                // Direct object
  "fertilisers": [...],         // Direct array
  "waste_water": {...}          // Direct object
}
```

### New CFT Request Structure (`newCFTrequestexample.json`)
The new API requires a **nested structure** with logical groupings:

```json
{
  "pathway": "Annuals v3",
  "dataQuality": "All estimated data",
  "inputData": {
    "cropDetails": {
      "assessmentYear": 2024,
      "cropType": "Alfalfa",
      "area": {"value": 1000, "unit": "hectares"},
      "cropYield": {...},
      "farmGate": {...}
    },
    "fertiliser": {
      "fertilisers": [...]      // Nested under fertiliser object
    },
    "fuelEnergy": {
      "usages": [...]           // direct_energy becomes fuelEnergy.usages
    },
    "machinery": {
      "machineryOperations": {
        "machineryUse": [...],  // Deeply nested
        "soilType": "Fine"
      }
    },
    // ... other nested sections
  },
  "farmDetails": {...},
  "farmIdentifier": "farm_01"
}
```

## Request Structure Changes

### Field Mapping Changes
| Old Field | New Field |
|-----------|-----------|
| `fertilisers[]` | `fertiliser.fertilisers[]` |
| `direct_energy[]` | `fuelEnergy.usages[]` |
| `pesticides[]` | `pesticide.applications[]` |
| `waste_water` | `wasteWater.treatments[]` |
| `machinery[]` | `machinery.machineryOperations.machineryUse[]` |
| `transport[]` | `transport.transports[]` |
| `irrigation[]` | `irrigation.events[]` |
| `farm` | `farmDetails` |
| `crop` | `cropDetails` (restructured) |

### Property Name Changes
| Old Property | New Property |
|--------------|--------------|
| `source` | `byVolumeEnergySource` |
| `usage.value` | `byVolumeEnergyUsed.value` |
| `category` | `byVolumeCategory` |
| `machinery` | `machine` |
| `fuel_type` | `fuelUse` |
| `operations` | `numberMachineryOperations` |
| `category_id` | `category` (string instead of number) |
| `type_id` | `type` (string instead of number) |

## Data Coverage Analysis

### ✅ Data Present in Both
- **Transport**: Old `transport[]` → New `transport.transports[]`
- **Fertilizers**: Old `fertilisers[]` → New `fertiliser.fertilisers[]`
- **Energy**: Old `direct_energy[]` → New `fuelEnergy.usages[]`
- **Irrigation**: Old `irrigation[]` → New `irrigation.events[]`
- **Machinery**: Old `machinery[]` → New `machinery.machineryOperations.machineryUse[]`
- **Pesticides**: Old `pesticides[]` → New `pesticide.applications[]`
- **Waste Water**: Old `waste_water` → New `wasteWater.treatments[]`
- **Farm Info**: Old `farm` → New `farmDetails`
- **Crop Info**: Old `crop` → New `cropDetails` (restructured)

### ❌ Data Only in Old Format (Will Be Lost)
- `co_products[]` - **Missing in new format**
- `processing[]` - **Missing in new format**  
- `storage[]` - **Missing in new format**
- `land_management.carbon_changes[]` - **Missing in new format**

### ⚡ Data Only in New Format (New Requirements)
- `residue` - Residue management (extracted from old `crop.residue`)
- `SOC` - Soil Organic Carbon with detailed land use history
- `nonCropEstimated` - Non-crop biomass estimation (intercrops, shade trees, hedges)
- `nonCropMeasured` - Non-crop biomass measurements  
- `landUseChangeBiomass` - Land use change biomass
- `refrigerants` - **Completely new section**
- `seedProduction` - **Completely new section**

## Response Structure Changes

### Current CFT Response Structure
```typescript
interface CftCropProductResponse {
  farm: {
    farm_identifier: string;
  },
  summary: CftSummary,           // Simple summary with string arrays
  total_emissions: CftTotalEmission[]  // Array of emission totals by name
}
```

### New CFT Response Structure
The new response is **much more complex** with:

1. **Metadata Section**:
   - `runMetadata` - Assessment metadata
   - `farmIdentifier` - Simple farm identifier

2. **Validation Reports**:
   - `inputDataValidationReport` - Detailed validation by model section

3. **Result Summary** (Similar but restructured):
   ```json
   {
     "resultSummary": {
       "assessmentYear": {
         "CO2eq": { "emissions": 0, "removals": 0, "balance": 0 }
       },
       "lifeCycle": {
         "CO2eq": { "emissions": 0, "removals": 0, "balance": 0 }
       }
     }
   }
   ```

4. **Detailed Results** (Completely new):
   - `resultDisaggregated` - Highly detailed breakdown by each model and category
   - `resultAggregations` - Various breakdown tables

## Migration Requirements

### Request Side Changes (ghg-emissions.query.ts:307)
1. **Structure Transformation**: Wrap flat structure in nested `inputData` object
2. **Field Mapping**: Update all mapping methods for new field names
3. **Data Type Changes**: Convert numeric IDs to string descriptors
4. **New Data Handling**: Handle missing data sections with defaults
5. **Data Loss Handling**: Remove/ignore obsolete fields

### Response Side Changes (ghg-emissions.query.ts:623)
1. **Response Interface**: Update `CftCropProductResponse` interface
2. **Mapping Logic**: Rewrite `mapPayload` method completely
3. **Data Extraction**: Extract data from new nested structure
4. **Lifecycle Handling**: Support both assessment year and lifecycle results

## Story Point Estimation: **21 Points**

### Breakdown:

#### Request Transformation (8 points)
- **5 points**: Complete restructuring of `CftCropProductRequest` interface and mapping logic
- **3 points**: Field name changes and nested structure mapping (13+ mapping methods to update)

#### Response Transformation (8 points)
- **5 points**: Complete rewrite of `mapPayload` method for new response structure
- **3 points**: Handle new detailed breakdowns (`resultDisaggregated`, `resultAggregations`)

#### Data Handling Challenges (3 points)
- **2 points**: Handle missing data sections (refrigerants, seedProduction, nonCropEstimated)
- **1 point**: Handle data loss (co_products, processing, storage) and validation

#### Testing & Integration (2 points)
- **1 point**: Update unit tests for all mapping methods
- **1 point**: Integration testing with new API format

### Justification for 21 Points:

1. **High Complexity**: Complete API migration requiring:
   - **13+ mapping methods** rewriting
   - **New response structure** complete overhaul
   - **Interface changes** throughout codebase

2. **Data Architecture Changes**: 
   - Flat structure → deeply nested structure
   - String IDs → descriptive strings  
   - Simple arrays → complex objects with metadata

3. **Risk Factors**:
   - **Breaking changes** to existing functionality
   - **Data loss** for some fields
   - **Missing data** needs default handling
   - **API compatibility** concerns

4. **Scope**:
   - **~15 files** affected (interfaces, mappings, tests)
   - **2+ weeks** development time
   - **Comprehensive testing** required

## Conclusion

This migration represents a **substantial architectural change** requiring:
- Complete restructuring of request/response handling
- Significant code changes across multiple files
- Careful handling of data loss and new requirements
- Comprehensive testing due to financial calculation impact

**Recommendation**: Plan this as a major feature with dedicated sprint allocation and thorough testing strategy.
