# Christmas Gift Draw Generator

A robust, transparent R/Quarto application for randomly assigning gift exchange partners for family Christmas parties. Features intelligent historical tracking, comprehensive validation, and edge case handling to ensure fair, valid assignments year after year.

## Overview

This tool generates random gift exchange assignments for the Boyer-Stewart family Christmas party with:
- ✅ **No same-couple assignments**: Partners never give to each other
- ✅ **Perfect matching**: Everyone gives and receives exactly one gift
- ✅ **Historical tracking**: Avoids repeating pairings from recent years (configurable)
- ✅ **Edge case handling**: Retry mechanism handles deadlock scenarios
- ✅ **Comprehensive validation**: 5 automatic checks ensure valid results
- ✅ **Full transparency**: Seeded random generation for reproducibility

## ⭐ New Features (2025 Update)

- 🔄 **Retry mechanism**: Attempts up to 1,000 orderings to find valid solution
- 📜 **Historical tracking**: Reads `history.csv` to avoid recent pairings
- ✅ **Automatic validation**: 5 checks ensure correctness
- 📊 **Enhanced reporting**: Statistics, validation results, and historical context
- 🛡️ **Robust error handling**: Clear messages for impossible configurations

## Files

### Core Files
- `xmas-draw.qmd` - Quarto source file with enhanced algorithm
- `xmas-draw.html` - Self-contained HTML output with results
- `history.csv` - Historical assignments (auto-loaded if present)

## Quick Start

### First Time Setup
```bash
# Clone or download the repository
cd xmas-draw

# Render to generate assignments
quarto render xmas-draw.qmd

# Open results
open xmas-draw.html
```

### Annual Workflow

**Step 1: Update Configuration**
```r
# In xmas-draw.qmd, update these lines:
CURRENT_YEAR <- 2026  # Change to current year
set.seed(YOUR_NEW_SEED)  # Get from Random.org
```

**Step 2: Get New Random Seed**
Visit: [Random.org](https://www.random.org/integers/?num=1&min=1000000&max=9999999&col=1&base=10&format=html&rnd=new)

**Step 3: Render**
```bash
quarto render xmas-draw.qmd
```

**Step 4: Review Output**
- Check all 5 validation checks pass ✅
- Review any repeated pairings (if flagged)
- Verify attempt count is reasonable (<100)

**Step 5: Save to History** (optional but recommended)
Uncomment these lines in `xmas-draw.qmd`:
```r
new_history <- rbind(
## Configuration

### Adjust Historical Lookback
```r
# In xmas-draw.qmd:
YEARS_TO_AVOID <- 2  # Default: last 2 years
                     # 1 = less strict (last year only)
                     # 3 = more strict (last 3 years)
```

### Add/Remove Family Members

Edit the `df` data frame in `xmas-draw.qmd`:
```r
df <- data.frame(
  couple = c(1, 1, 2, 2, 3, 3, 4, 4, 5, 5),  # Couple IDs
  giver = c(
    "Alex", "Hannah",    # Couple 1
    "Chris", "Jama",     # Couple 2
    "Rick", "Vesta",     # Couple 3
    "Zane", "Chin",      # Couple 4
    "Morgan", "Taylor"   # Couple 5 (NEW)
  ),
  recipient = NA
)
```

**Important**: Keep couples together with matching couple IDs.

## Features

### Robustness
- 🔄 **Retry mechanism**: Up to 1,000 attempts to find valid solution
- 🛡️ **Edge case handling**: Prevents deadlock scenarios
- ✅ **5 validation checks**: Ensures correctness automatically
- 🎯 **Smart fallback**: Prefers fresh pairings, uses any valid when necessary

### Historical Intelligence
- 📜 **Multi-year tracking**: Reads `history.csv` automatically
- 🎲 **Avoidance preference**: Tries to avoid recent pairings
- 📊 **Historical reporting**: Shows patterns and repeated pairings
- 💾 **Easy persistence**: Simple uncomment to save results

### User Experience
- 📈 **Detailed output**: Statistics, validation, and historical context
- ✅ **Visual indicators**: Clear ✅/❌ for all checks
- 📱 **Responsive design**: Works on mobile and desktop
- 🔍 **Auditable code**: Code-fold feature for transparency
- 🎨 **Professional formatting**: Tables and emoji indicators

### Technical
- **Reproducible**: Same seed always produces same results
- **Self-contained**: HTML includes all resources (no external dependencies)
- **Fast**: Typically finds solution in <1 second
- **Scalable**: Works for families with 4-20+ people

## Validation Checks

Every generated assignment automatically validates:

1. ✅ **All assigned**: No one left out (no NA values)
2. ✅ **No duplicates**: Each person receives from exactly one giver
3. ✅ **No self-gifts**: No one gives to themselves
4. ✅ **No couples**: Partners don't give to each other
5. ✅ **Perfect matching**: Everyone gives exactly once, receives exactly once

## Example Output Sections

### Assignment Table
| Couple | Giver  | Receiver |
|--------|--------|----------|
| 1      | Alex   | Vesta    |
| 1      | Hannah | Chris    |
| ...    | ...    | ...      |

### Validation Results
✅ **All validation checks passed!**
- ✅ All participants have assignments
- ✅ No duplicate recipients
- ✅ No self-assignments
- ✅ No same-couple assignments
- ✅ Everyone receives exactly one gift

### Historical Context
📜 **Recent Assignments (Last 2 years):**
✅ No pairings repeated from the last 2 years!

## Troubleshooting

### High Attempt Count (>100)
**Cause**: Restrictive history limits options
**Solution**: Normal behavior, or reduce `YEARS_TO_AVOID`

### "Failed after 1000 attempts"
**Cause**: Impossible constraint configuration
**Check**: Even number of couples? History too restrictive?
**Solution**: Reduce `YEARS_TO_AVOID` or check data

### History Not Loading
**Check**: 
- `history.csv` in same directory as `.qmd` file?
- File format: `year,giver,recipient` (CSV with header)
- Names match exactly (case-sensitive)?

### Repeated Pairing Warning
**Explanation**: Algorithm tried to avoid but no other valid option existed
**Action**: This is expected behavior when constraints are tight

## License

MIT License (see LICENSE file)

## Tips

💡 **Pro Tips:**
- Always use a fresh seed from Random.org each year
- Backup `history.csv` to cloud storage
- Keep old HTML files (rename by year)
- Test with different seed before finalizing
- Review validation section before distributing
- Consider git for version control

🎄 **Happy Holidays!** 🎁
   ```bash
   quarto render xmas-draw.qmd
   ```
6. Open `xmas-draw.html` to view assignments

### Modify Participants

Edit the `df` data frame in `xmas-draw.qmd`:
```r
df <- data.frame(
  couple = c(1, 1, 2, 2, 3, 3, 4, 4),  # Couple IDs
  giver = c(
    "Alex", "Hannah",    # Couple 1
    "Chris", "Jama",     # Couple 2
    "Rick", "Vesta",     # Couple 3
    "Zane", "Chin"       # Couple 4
  ),
  recipient = NA
)
```

## Features

- **Reproducible**: Same seed always produces same results
- **Self-contained**: HTML output includes all resources
- **Auditable**: Code-fold feature allows reviewing the logic
- **Responsive**: Works on mobile and desktop browsers

## License

MIT License (see LICENSE file)

## Notes

- Generated assignments are saved in the HTML file
- Keep the seed documented for reproducibility
- The HTML file can be shared directly with family members
- Code is visible but collapsed by default in the HTML output
