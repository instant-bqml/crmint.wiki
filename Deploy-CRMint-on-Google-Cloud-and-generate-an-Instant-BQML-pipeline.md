## Step by step deployment

1. Go to https://console.cloud.google.com
1. Select or create your project
1. Click "Cloud Shell" button
    ![Cloud Shell Button](https://drive.google.com/uc?id=18F_fFqBSIzZUHbt68FMzwLiLW6SIDkTh)


You are now ready to copy-paste these commands into the Cloud Shell Terminal:

```sh
# Double check if a Cloud Project is selected.
[ "$GOOGLE_CLOUD_PROJECT" == "" ] && echo -n 'Input a Cloud Project ID: ' && read project_id && gcloud config set project "$project_id"
# Grab the repository, install the command line, and deploy.
bash <(curl -Ls https://raw.githubusercontent.com/instant-bqml/crmint/master/scripts/install.sh)
# Generate & import an Instant BQML pipeline.
Fill out the [Instant BQML form](https://instant-bqml.appspot.com/) and upload your custom pipelines.
```

**Congratulations, you have deployed CRMint from the Instant BQML fork!**