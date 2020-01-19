# search who calls

~~~shell

#!/usr/bin/ksh -p

BASE_DIR="/home/appadm/workspace/SearchRoute"
ENV_DIR=${BASE_DIR}/prop
OUTPUT_DIR=${BASE_DIR}/output
DATA_DIR=${BASE_DIR}/SamplePJ/sgathering_myserver_web
TABLE_LIST=`cat ${ENV_DIR}/table_list.env`
OUTPUT_FILE=${OUTPUT_DIR}/out.csv
OUTPUT_FILE_XML=${OUTPUT_DIR}/outXml.csv
OUTPUT_FILE_TASK=${OUTPUT_DIR}/outTask.csv
OUTPUT_FILE_TEMP=${OUTPUT_DIR}/out_temp.csv
OUTPUT_FILE_SEARCH_TARGET=${OUTPUT_DIR}/search_target.csv
set -A targetKeys $(cat ${OUTPUT_FILE_TASK})

echo "SearchSource START"
#counter=1
#echo $counter
echo -n > ${OUTPUT_FILE_TEMP}
echo -n > ${OUTPUT_FILE_SEARCH_TARGET}
func_searchWhoCalls() {
typeset targetKeys=$1
#echo "The parameter is ${targetKeys[*]}"
if [[ -z $targetKeys ]];then
    echo "End of the fucntion :func_searchWhoCalls()"
    return 1
fi

for searchKey in ${targetKeys[*]}
do
# xxx.java
searKeyOfFileName=$(print $searchKey |awk -F'.' '{print $(NF-1)"."$NF}')
#echo "searKeyOfFileName=$searKeyOfFileName"

# xxx
searchKeyStr=$(print $searchKey |awk -F'.' '{print $(NF-1)}')
#echo "searchKeyStr=$searchKeyStr"

# "implements xxx|extends xxx"
searchKeyForMatch="implements ${searchKeyStr}|extends ${searchKeyStr}"
#echo "searchKeyForMatch=$searchKeyForMatch"

#str='find . -not -name '$searKeyOfFileName.java' -type f | xargs egrep ' $searchKeyStr |\.$searchKeyStr;' '
# | awk -v sKeyMatch="${searchKeyForMatch}"" -v skey="${searchKeyStr}"" -F':'  '{ print $2 ;num=match($2,"sKeyMatch");if(num<=0) print skey","$1 }' >>${OUTPUT_FILE_TEMP}  '
#echo $str
find ${DATA_DIR} -not -name "${searKeyOfFileName}" -type f | xargs egrep " ${searchKeyStr} |\.${searchKeyStr};" | sed 's#/#.#g' |awk -v sKeyMatch="${searchKeyForMatch}" -v skey="${searchKeyStr}" -F':'  '{if(match($2,"sKeyMatch")<=0) print skey","$1 }' |uniq >>${OUTPUT_FILE_TEMP}  
#echo "----"
done
cat ${OUTPUT_FILE_TEMP} >> ${OUTPUT_FILE_SEARCH_TARGET}
set -A targetKeys $(cat ${OUTPUT_FILE_TEMP})

echo -n >${OUTPUT_FILE_TEMP}

#counter=$((counter+1))
#echo $counter
#echo "targetKeys=$targetKeys"
func_searchWhoCalls $targetKeys
}
func_searchWhoCalls $targetKeys

echo "SearchSoruce END"

~~~