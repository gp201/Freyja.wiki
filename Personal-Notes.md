## Debug Plot Module
```json
{
	// Use IntelliSense to learn about possible attributes.
	// Hover to view descriptions of existing attributes.
	// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
	"version": "0.2.0",
	"configurations": [
		{
			"name": "Debug Plot",
			"type": "python",
			"request": "launch",
			"program": "${workspaceFolder}/freyja/_cli.py",
            "args": ["plot",
                    "freyja/data/aggregated_result.tsv",
					"--lineages",
                    "--output", "plot_4.pdf",
                    "--times", "freyja/data/times_metadata.csv",
                    "--interval", "W-SAT",
					"--config", "freyja/data/plot_config.yml"
				],
			"console": "integratedTerminal",
			"justMyCode": true
		}
	]
}
```