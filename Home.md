Welcome to the go-sql-query-into-map-string-string wiki!

package main

import (
	"database/sql"
	"fmt"
	_ "github.com/go-sql-driver/mysql"
)

var db *sql.DB

func init() {
	var err error
	db, err = sql.Open("mysql", `root:123456%@tcp(192.168.11.161:3306)/test`)
	if nil != err {
		println(err.Error())
	}
}
func main() {
	rows, _ := db.Query("select *  from device")
	r, _ := queryRows(rows)
	fmt.Printf("%#v\n", r)
}

/**
look at here
*/
func queryRows(rows *sql.Rows) ([]map[string]string, error) {
	var results []map[string]string

	columnsName, err := rows.Columns()
	columnsValuePtr := make([]interface{}, len(columnsName))

	for i := range columnsName {
		columnsValuePtr[i] = new(sql.NullString)
	}

	for rows.Next() {
		result := make(map[string]string)
		err = rows.Scan(columnsValuePtr...)
		if err != nil {
			return results, err
		}
		for i := range columnsName {
			result[columnsName[i]] = (*columnsValuePtr[i].(*sql.NullString)).String
		}

		results = append(results, result)
	}
	return results, err
}

//out put
[map[RX_port_number:2 TX_port_number:2 access_control_method:0 access_mode: affiliated_TAList: affiliated_distribution_system: aisle:31232 alarm_count:0 alarm_severity: area:1 area_code:QG area_name:全国 business_department: cell_id:0 cell_status:0 cluster: code_address: coverage_scenario_attribute: dev_plmn:0 device_name:haha device_type_id:1 eNodeB_logo: eNodeB_name: earfcndl:0 enb_type:0 expiration_date:0 fw_version:V1.0.R3.0 grid: group_id:4 hw_version:V1.0 id:2 import_date: install_detailed_address: installation_latitude:0 installation_longitude:0 ip:10.1.1.160 login_time:2020-11-30 14:43:41 lot:2020-10-16 18:05:06 mac: maintenance_team: maintenance_team_contact: manufacture_date:1970-01-01 04:00:00 model_name: mr_enable: mr_endtime: mrtask_status:0 network_element_rank: notify_address:http://10.1.1.160:80/notify/?id=1 notify_password: notify_username: online_status:0 owner:你你你你你你你你你你 phycell_id:0 plant_capacity:24dB reboot_time:2020-10-16 18:05:06 register_status:1 rftx_status:0 scenario_name: scenario_type: site_name: sn:ZGSCFDDV1 subordinate_branch: subzone: tac:0 telephone:18095056042 uid:1 use_case:1] map[RX_port_number:2 TX_port_number:2 access_control_method:0 access_mode:0 affiliated_TAList: affiliated_distribution_system: aisle:31232 alarm_count:0 alarm_severity: area:267 area_code:QG/SC/CD area_name:全国/四川省/成都市 business_department: cell_id:0 cell_status:0 cluster: code_address: coverage_scenario_attribute: dev_plmn:46000 device_name:01E0B0-XW00HDV00044 device_type_id:1 eNodeB_logo: eNodeB_name: earfcndl:100 enb_type:1 expiration_date:0 fw_version:V1.18.10 grid: group_id:5 hw_version:V1.0 id:3 import_date: install_detailed_address: installation_latitude:0 installation_longitude:0 ip:10.1.1.169 login_time:2020-11-13 14:24:38 lot:2020-12-16 17:34:12 mac: maintenance_team: maintenance_team_contact: manufacture_date:2018-04-23 12:00:00 model_name:LTE FDD mr_enable: mr_endtime: mrtask_status:0 network_element_rank: notify_address:http://10.1.1.169:5400 notify_password: notify_username: online_status:1 owner:test phycell_id:242 plant_capacity:24dB reboot_time:2020-12-10 18:14:55 register_status:1 rftx_status:1 scenario_name: scenario_type: site_name: sn:XW00HDV00044 subordinate_branch: subzone: tac:1234 telephone:18095056042 uid:1 use_case:0] map[RX_port_number:2 TX_port_number:2 access_control_method:0 access_mode:
affiliated_TAList: affiliated_distribution_system: aisle:31232 alarm_count:0 alarm_severity: area:267 area_code:QG/SC/CD area_name:四川省/成都市 business_department: cell_id:24752525 cell_status:0 cluster: code_address: coverage_scenario_attribute: dev_plmn:46027 device_name:01E0B0_ZGSC81_TR098 device_type_id:1 eNodeB_logo: eNodeB_name: earfcndl:300 enb_type:1 expiration_date:0 fw_version:V1.18.11 grid: group_id:4 hw_version:V1.0 id:4 import_date:2020-11-17 14:37:45 install_detailed_address: installation_latitude:0 installation_longitude:0 ip:192.168.11.15 login_time:2020-11-28 16:19:22 lot:2020-12-02 17:43:54 mac: maintenance_team: maintenance_team_contact: manufacture_date:2019-06-23 12:00:00 model_name:LTE FDD mr_enable: mr_endtime: mrtask_status:0 network_element_rank: notify_address:http://192.168.11.15:5400 notify_password: notify_username: online_status:0 owner: phycell_id:1 plant_capacity:24dB reboot_time:2020-12-02 17:35:23 register_status:1 rftx_status:0 scenario_name: scenario_type: site_name: sn:MOBIFDDV0001 subordinate_branch: subzone: tac:2 telephone: uid:1 use_case:0]]
