# To-Do

Before deploying the Current Week target feature, apply
`supabase/migrations/20261226101500_add_target_week.sql` to the Supabase database
(for example, in the Supabase SQL Editor). It adds the nullable `target_week`
date used to store the Monday that anchors each task's target week.
