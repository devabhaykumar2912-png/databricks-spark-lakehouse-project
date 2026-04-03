# Databricks Asset Bundles (DAB) Guide

## What is DAB?

Databricks Asset Bundles is a framework for defining and deploying Databricks resources as code. It enables Infrastructure as Code (IaC) practices for Databricks workspaces.

## Key Concepts

### Bundle Configuration
The main configuration file is `.databricks/bundle.yaml`. It defines:
- Resource definitions (jobs, notebooks, pipelines)
- Workspace configuration
- Environment-specific overrides
- Variables and parameters

### Environments
DAB supports multiple environments (dev, staging, prod) with different configurations:

```yaml
environments:
  dev:
    workspace:
      root_path: /Workspace/dev
  prod:
    workspace:
      root_path: /Workspace/prod
```

### Resources
Resources include:
- **Notebooks**: Python, SQL, R, Scala code
- **Jobs**: Scheduled or triggered tasks
- **Pipelines**: Delta Live Tables pipelines
- **Clusters**: Compute configurations
- **Catalogs & Tables**: Unity Catalog resources
- **Policies**: Access control policies

## Bundle File Structure

```
.databricks/
├── bundle.yaml           # Main configuration
└── bundle-resources.yaml # Modular resource definitions
```

## Common Commands

### Validate Bundle
```bash
databricks bundle validate
databricks bundle validate -e prod
```

### Deploy Bundle
```bash
databricks bundle deploy        # Deploy to default env
databricks bundle deploy -e dev # Deploy to specific env
```

### List Deployed Resources
```bash
databricks bundle list
databricks bundle list -e prod
```

### Remove Bundle
```bash
databricks bundle destroy -e dev
```

## Best Practices

### 1. Modular Configuration
Split configuration into multiple files:
```yaml
includes:
  - ./bundle-resources.yaml
  - ./bundle-jobs.yaml
```

### 2. Environment Parity
Keep environments consistent with minimal differences:
```yaml
environments:
  dev:
    resources:
      clusters:
        num_workers: 1
  prod:
    resources:
      clusters:
        num_workers: 4
```

### 3. Parameter Management
Use variables for flexibility:
```yaml
resources:
  jobs:
    my_job:
      tasks:
        - notebook_task:
            notebook_path: ${workspace.root_path}/notebooks/my_notebook
```

### 4. Cluster Configuration
Separate cluster definitions from job definitions:
```yaml
resources:
  clusters:
    etl_cluster:
      spark_version: "14.3.x-scala2.12"
      node_type_id: "i3.xlarge"
```

### 5. Secret Management
Use Databricks Secret Scopes:
```yaml
# In bundle.yaml
variables:
  db_password: ${secrets.default.db_password}
```

## Deploying Notebooks

### Notebook Path Mapping
```yaml
resources:
  notebooks:
    etl_notebook:
      path: ./notebooks/ETL/01_bronze_ingest.py
      # Deployed to: /Workspace/databricks-spark-lakehouse/notebooks/ETL/01_bronze_ingest
```

### Notebook Parameters
```yaml
resources:
  jobs:
    my_job:
      tasks:
        - notebook_task:
            notebook_path: /path/to/notebook
            base_parameters:
              environment: "prod"
              debug_mode: "false"
```

## Creating Jobs with DAB

```yaml
resources:
  jobs:
    daily_pipeline:
      name: "Daily ETL Pipeline"
      description: "Production ETL job"
      tasks:
        - task_key: "extract"
          notebook_task:
            notebook_path: /path/to/extract_notebook
          new_cluster:
            spark_version: "14.3.x-scala2.12"
            node_type_id: "i3.xlarge"
            num_workers: 2
          timeout_seconds: 3600
        
        - task_key: "transform"
          depends_on:
            - task_key: "extract"
          notebook_task:
            notebook_path: /path/to/transform_notebook
          existing_cluster_id: ${clusters.etl_cluster.id}
      
      schedule:
        quartz_cron_expression: "0 2 * * ?"
        timezone_id: "UTC"
      
      max_concurrent_runs: 1
      
      email_notifications:
        on_failure:
          - admin@company.com
```

## Managing Secrets

### Create Secret Scope in CLI
```bash
databricks secrets create-scope --scope my_scope
databricks secrets put --scope my_scope --key db_password
```

### Use in DAB
```yaml
variables:
  database:
    password: ${secrets.my_scope.db_password}
```

### Use in Notebooks
```python
password = dbutils.secrets.get(scope="my_scope", key="db_password")
```

## Troubleshooting

### Issue: "Resource already exists"
**Solution**: Use `databricks bundle destroy -e prod` before redeploying

### Issue: "Invalid path in bundle"
**Solution**: Verify paths are correct relative to bundle.yaml location

### Issue: "Permission denied"
**Solution**: Check workspace permissions and ensure token has necessary scopes

### Issue: "Variables not resolved"
**Solution**: Use proper variable syntax: `${variable.name}`

## Learning Resources

- [Official DAB Documentation](https://docs.databricks.com/en/_extras/bundles/index.html)
- [Bundle Lifecycle](https://docs.databricks.com/en/_extras/bundles/deploy.html)
- [Resources Reference](https://docs.databricks.com/en/_extras/bundles/resources.html)
- [Environment Management](https://docs.databricks.com/en/_extras/bundles/environments.html)