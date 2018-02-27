## AWS s3 cp

https://stackoverflow.com/questions/26326408/difference-between-s3cmd-boto-and-aws-cli

https://serverfault.com/questions/737507/how-to-upload-a-large-file-using-aws-commandline-when-connection-may-be-unreliab

```
# wildcard ? awkwardly supported
aws s3 cp sta_cam139D_2017-11-02 s3://alex-chute-data/ --recursive --exclude "*" --include "*05h*"  --include "*06h*"  --include "*17h*" --include "*18h*"

# metadata ? Yes
aws s3 cp --metadata profile_id=3748 tau_C0AE_2017_11_16_8_0.7z  s3://alex-admin/
```

-> No way to keep directory structure intact when copying a folder with subfolders (it results in a flat list of files...), either with `aws s3 cp` and `aws s3 sync`
https://serverfault.com/questions/682708/copy-directory-structure-intact-to-aws-s3-bucket

https://github.com/aws/aws-cli/issues/2069


## mc 
https://github.com/minio/mc
multipart, no metadata

## s3cmd 
https://github.com/s3tools/s3cmd 

http://s3tools.org/usage

http://s3tools.org/s3cmd-howto

multipart natively, ability to set AWS s3 metadata : i.e. for a `profile-id` metadata field : `--add-header x-amz-meta-profile-id:3733 `

https://community.exoscale.ch/documentation/storage/metadata/
https://blog.miguelangelnieto.net/posts/multipart_uploads_to_s3.html

```
sudo pip install s3cmd
    http://s3tools.org/usage

     Put file into bucket
          s3cmd put FILE [FILE...] s3://BUCKET[/PREFIX]

      --limit-rate=LIMITRATE
                            Limit the upload or download speed to amount bytes per
                            second.  Amount may be expressed in bytes, kilobytes
                            with the k suffix, or megabytes with the m suffix

# wildcard? Yes
s3cmd put file-* s3://logix.cz-test/

# metadata? yes
s3cmd put file s3://logix.cz-test/ --add-header x-amz-meta-profile-id:3733 

# limit upload bandwidth? Yes    
s3cmd put file-* s3://logix.cz-test/ --limit-rate=90k 

s3cmd put {} s3://alex-chute-data/   –add-header='Cache-Control: public, max-age=31536000' 
```



## s4cmd = s3cmd multithread

https://github.com/bloomreach/s4cmd

- a python2/3 script in 1500 lines using boto3 : `pip install s4cmd`

## s3-parallel-put

s3-parallel-put speeds the uploading of many small keys to Amazon AWS S3 by executing multiple PUTs in parallel.

https://github.com/mishudark/s3-parallel-put

https://chris-lamb.co.uk/posts/uploading-large-number-files-to-amazon-s3

- a Python2 (only) script using boto

## s3-cli

inplace replace to s3cmd, written in Node : `sudo npm install -g s3-cli`

https://github.com/andrewrk/node-s3-cli

- Supports a subset of s3cmd's commands and parameters including put, get, del, ls, sync, cp, mv
- When syncing directories, instead of uploading one file at a time, it uploads many files in parallel resulting in more bandwidth.
- Uses multipart uploads for large files and uploads each part in parallel.
- Retries on failure


