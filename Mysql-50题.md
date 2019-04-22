
11
select * from student a left join score b on a.s_id=b.s_id group by a.s_id having count(b.c_id)<(select count(*) from course);
