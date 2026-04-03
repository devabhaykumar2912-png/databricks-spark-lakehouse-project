# Troubleshooting Guide

## Common Issues and Solutions

### Installation Issues

#### "Python version not supported"
- **Cause**: Python < 3.9 installed
- **Solution**:
  ```bash
  python --version
  # Install Python 3.9+
  # Create new venv with python3.9 -m venv venv
  ```

#### "pip install fails"
- **Cause**: Outdated pip or network issue
- **Solution**:
  ```bash
  pip install --upgrade pip
  pip install -r requirements.txt --no-cache-dir
  ```

### Databricks CLI Issues

#### "databricks: command not found"
- **Cause**: CLI not installed or not in PATH
- **Solution**:
  ```bash
  pip install databricks-cli
  databricks --version
  ```

#### "Authentication token invalid"
- **Cause**: Token expired or incorrect workspace URL
- **Solution**:
  ```bash
  databricks configure --token
  # Enter correct workspace URL and token
  ```

### DAB Deployment Issues

#### "Bundle validation failed"
- **Cause**: Invalid YAML syntax or missing resources
- **Solution**:
  ```bash
  # Check YAML syntax
  databricks bundle validate

  # Review error message
  # Fix .databricks/bundle.yaml
  ```

#### "Permission denied on deploy"
- **Cause**: Insufficient workspace permissions
- **Solution**:
  - Verify token has required scopes
  - Check workspace-level permissions
  - Ensure user can create resources

#### "Resource name already exists"
- **Cause**: Deploying to workspace with existing resources
- **Solution**:
  ```bash
  # Option 1: Destroy and redeploy
  databricks bundle destroy -e dev

  # Option 2: Use different names in bundle.yaml
  # Change 'name:' fields
  ```

### Data Pipeline Issues

#### "Job execution timed out"
- **Cause**: Insufficient cluster resources or slow processing
- **Solution**:
  - Increase cluster size in bundle.yaml
  - Increase timeout_seconds in job definition
  - Optimize Spark code (add partitioning, caching)
  - Check cluster logs for bottlenecks

#### "DataFrame not found in notebook"
- **Cause**: Missing import or variable scope issue
- **Solution**:
  ```python
  # Ensure imports are included
  from pyspark.sql import SparkSession

  # Use correct variable names
  # Check Cmd execution order in notebook
  ```

#### "Null values in quality checks"
- **Cause**: Missing data or incomplete transformations
- **Solution**:
  - Review data at each layer (Bronze → Silver → Gold)
  - Check null handling in transformation logic
  - Validate source data quality
  - Add data validation checks earlier

### Testing Issues

#### "pytest: command not found"
- **Cause**: pytest not installed
- **Solution**:
  ```bash
  pip install pytest pytest-spark
  ```

#### "Test passes locally but fails in Spark"
- **Cause**: Local and Spark environments differ
- **Solution**:
  - Use pytest-spark fixtures
  - Test with actual Spark types
  - Check partitioning behavior

#### "Import errors in tests"
- **Cause**: PYTHONPATH not set correctly
- **Solution**:
  ```bash
  export PYTHONPATH="${PYTHONPATH}:$(pwd)"
  pytest tests/
  ```

### Performance Issues

#### "Spark job running slowly"
- **Cause**: Unoptimized queries or insufficient resources
- **Solution**:
  - Enable adaptive query execution
  - Add query statistics: `ANALYZE TABLE`
  - Use proper partitioning
  - Cache frequently accessed data
  - Increase cluster size

#### "Out of memory error"
- **Cause**: Dataset too large for cluster memory
- **Solution**:
  - Increase cluster workers
  - Increase node type size
  - Repartition data: `df.repartition(100)`
  - Use spillable operations carefully

### Git & CI/CD Issues

#### "GitHub Actions workflow fails"
- **Cause**: Missing secrets or invalid configuration
- **Solution**:
  - Verify GitHub Secrets are set:
    - DATABRICKS_HOST
    - DATABRICKS_TOKEN
  - Check workflow YAML syntax
  - Review action logs for specific error

#### "Merge conflict in bundle.yaml"
- **Cause**: Multiple branches modified same file
- **Solution**:
  - Resolve manually in IDE
  - Ensure valid YAML after merge
  - Test locally: `databricks bundle validate`

## Debug Mode

### Enable Debug Logging
```bash
export DATABRICKS_DEBUG_HEADERS=true
databricks bundle deploy -e dev
```

### Check Cluster Logs
```bash
# In Databricks workspace
# Jobs → Job name → Recent runs → click run → Logs
```

### Monitor Performance
```python
# In notebook
spark.conf.set("spark.sql.planChangeLog.level", "WARN")
df.explain()  # Shows query plan
```

## Support Resources

- **Official Docs**: https://docs.databricks.com
- **Community Forums**: https://community.databricks.com
- **GitHub Issues**: File issues in project repository
- **Databricks Support**: Submit support ticket

## Getting Help

1. **Describe the issue**: What were you trying to do?
2. **Show the error**: Full error message and stack trace
3. **Provide context**: Environment, code snippet, configuration
4. **Attempted solutions**: What have you already tried?

Example:
```
Issue: Daily ETL job fails during bronze ingest

Error:
  File "src/transformations/bronze/raw_data_processor.py", line 45, in ingest_data
    raise Exception("Failed to read source")

Context:
  - Environment: prod
  - Cluster: i3.xlarge with 2 workers
  - Source: CSV file at s3://bucket/data.csv

Attempts:
  - Verified S3 credentials ✓
  - Increased timeout to 3600s ✓
  - Checked cluster health ✓
```